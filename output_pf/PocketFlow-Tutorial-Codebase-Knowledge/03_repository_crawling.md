# Chapter 3: Repository Crawling

Welcome back! In [Shared State](02_shared_state.md), we saw the shared notebook that every worker reads from and writes to. Now let's follow the very first worker, `FetchRepo`, as it fills in the notebook's first important page: `shared["files"]`.

If you need a refresher on where this worker sits in the assembly line, revisit [Tutorial Flow Orchestration](01_tutorial_flow_orchestration.md). `FetchRepo` is step one — before anything can be taught, someone has to gather the raw material.

## The Problem: An LLM Cannot Read a Folder by Itself

Here is our central use case. You point the tool at a project in one of two ways:

```bash
python main.py --repo https://github.com/example/demo
python main.py --dir ./my_local_project
```

Either way, you expect the later steps to read the code and explain it. But an LLM (the AI model used later) cannot open your folder or visit GitHub on its own. It can only read text that *we* hand to it.

And we cannot hand it *everything*. A real repo may contain huge data files, binary files, tests, cache folders, and a `.git` folder full of internal bookkeeping. Feeding all of that to an LLM would be wasteful, expensive, and confusing — like asking a student to learn from a library by dumping every shelf, including the oversized atlases and duplicate phone books, onto their desk.

So we need a librarian. Someone who:

1. Goes to the right shelf — a remote GitHub repo *or* a local folder
2. Pulls only relevant books — the right file types
3. Skips oversized or forbidden books — too-big files, excluded folders, `.gitignore` rules
4. Hands the teacher a neat, numbered stack of books

That librarian is `FetchRepo` in `nodes.py`, helped by two specialist crawlers in `utils/`.

## The Big Picture

`FetchRepo` itself does not download or walk files directly. It makes one decision — *GitHub or local?* — and delegates the hard work:

```mermaid
flowchart TD
    A["FetchRepo prep"] --> B{"repo_url?"}
    B -->|yes| C["crawl_github_files"]
    B -->|no| D["crawl_local_files"]
    C --> E["dict to list of tuples"]
    D --> E
    E --> F["shared['files']"]
```

Both specialists end in the same place: a neat list stored in the shared notebook. Let's watch that happen with a tiny dummy example.

## A Dummy Example, Start to Finish

Imagine the `demo` repo contains `main.py`, `nodes.py`, a giant `data.bin`, and a `tests/` folder you asked to exclude.

```mermaid
sequenceDiagram
    participant M as main.py
    participant FR as FetchRepo
    participant C as Crawler
    participant S as shared
    M->>FR: prep(shared)
    FR->>C: crawl with patterns and size limit
    C-->>FR: {"files": {path: content}}
    FR->>S: post writes shared["files"]
```

Step by step:

1. `main.py` starts the Flow with inputs in `shared`, including `repo_url`.
2. `FetchRepo.prep()` reads those inputs and packs them on a tray (remember `prep` → `exec` → `post` from [Shared State](02_shared_state.md)).
3. `FetchRepo.exec()` sees a `repo_url`, so it calls `crawl_github_files`.
4. The crawler walks the repo, keeps `main.py` and `nodes.py`, skips `data.bin` for being too big, and skips `tests/` because you excluded it.
5. `FetchRepo.post()` writes the result as `shared["files"]`, ready for the next worker.

## What Goes In, What Comes Out

Before the run, `shared` holds settings. Here is a simplified version:

```python
shared = {
    "repo_url": "https://github.com/example/demo",
    "local_dir": None,
    "project_name": None,  # will be guessed -> "demo"
    "include_patterns": {"*.py", "*.md"},
    "exclude_patterns": {"tests/*"},
    "max_file_size": 1_000_000,
    "github_token": None,
}
```

Each key has a simple job. `repo_url` *or* `local_dir` says where to crawl. `project_name` may be `None` if you didn't provide one. The patterns and `max_file_size` are the librarian's rules for which books to pull. The token is optional — needed for private repos, helpful to avoid GitHub rate limits on public ones.

After `FetchRepo` runs, two things have changed:

```python
print(shared["project_name"])  # demo
print(len(shared["files"]))    # e.g. 12
print(shared["files"][0][0])   # first path, e.g. "main.py"
```

The project now has a name, and `shared["files"]` is a list of `(path, content)` pairs. That list is the raw material every later LLM step will read.

## The Four Filters: How the Librarian Chooses Books

Both crawlers apply the same idea of filtering, just on different shelves:

| Filter | Question it answers | Example |
|---|---|---|
| Include patterns | "Only pull files that look like this" | `*.py`, `*.md` |
| Exclude patterns | "Never pull files that look like this" | `tests/*`, `*.pyc` |
| Max file size | "Is this book too big to carry?" | skip files over the limit |
| `.gitignore` (local only) | "Did the project owner already ban this?" | whatever is listed in `.gitignore` |

The `*` is a wildcard, meaning "anything". So the rules might look like this:

```python
include_patterns = {"*.py", "*.md"}   # keep only these
exclude_patterns = {"tests/*", "*.pyc"} # drop these even if included
```

In plain English: "Pull Python and Markdown books, but leave the tests room and compiled files on the shelf." Exclude wins over include, and oversized files are skipped no matter what. This keeps the LLM's desk manageable.

## Under the Hood Part 1: `FetchRepo` in `nodes.py`

### Step 1: `prep()` reads the notebook and guesses a name

`prep()` only reads `shared` and builds the tray for `exec()`:

```python
def prep(self, shared):
    repo_url = shared.get("repo_url")
    local_dir = shared.get("local_dir")
    # required settings come straight from shared:
    include = shared["include_patterns"]
    return {"repo_url": repo_url, "local_dir": local_dir, ...}
```

Notice the pattern from Chapter 2: `.get(...)` for optional values like `repo_url`, and direct `shared["..."]` lookups for required settings like patterns, so mistakes show up early.

If you didn't give a project name, `prep()` guesses one:

```python
if not project_name:
    if repo_url:
        project_name = repo_url.split("/")[-1].replace(".git", "")
    else:
        project_name = os.path.basename(os.path.abspath(local_dir))
    shared["project_name"] = project_name
```

For `https://github.com/example/demo`, the last chunk is `demo`. For a local folder `/home/you/my_cool_app`, the last chunk is `my_cool_app`. Simple, predictable, and written back to `shared` so every later worker can use it.

### Step 2: `exec()` picks a specialist crawler

This is the one big decision. If there is a `repo_url`, the source is remote:

```python
if prep_res["repo_url"]:
    result = crawl_github_files(
        repo_url=prep_res["repo_url"],
        token=prep_res["token"],
        include_patterns=prep_res["include_patterns"],
        exclude_patterns=prep_res["exclude_patterns"],
        max_file_size=prep_res["max_file_size"],
    )
```

`crawl_github_files` lives in `utils/crawl_github_files.py` and handles all the GitHub-specific details, so `FetchRepo` stays short and calm.

Otherwise, the source must be a local folder:

```python
else:
    result = crawl_local_files(
        directory=prep_res["local_dir"],
        include_patterns=prep_res["include_patterns"],
        exclude_patterns=prep_res["exclude_patterns"],
        max_file_size=prep_res["max_file_size"],
    )
```

`crawl_local_files` lives in `utils/crawl_local_files.py`. In both cases `FetchRepo` also passes `use_relative_paths=True`, which means paths come back short and friendly — `"nodes.py"` instead of `"/home/you/project/nodes.py"`.

### Step 3: Convert the result and fail loudly if empty

Both crawlers return a dictionary, but later workers want a list. So `exec()` converts it:

```python
files_list = list(result.get("files", {}).items())
# {"main.py": "..."} becomes [("main.py", "...")]
if len(files_list) == 0:
    raise ValueError("Failed to fetch files")
return files_list
```

That one `.items()` call turns a path-to-content dictionary into a list of `(path, content)` tuples. And if nothing was found, it raises an error immediately — better to stop now than ask an LLM to explain an empty project.

### Step 4: `post()` writes the page

Finally, the handoff to the next worker:

```python
def post(self, shared, prep_res, exec_res):
    shared["files"] = exec_res
```

One line, just like in [Shared State](02_shared_state.md). The tray becomes the `"files"` page in the notebook, and the Flow moves on.

## Under the Hood Part 2: The Two Specialist Crawlers in `utils/`

Both crawlers make the same promise, which is why `FetchRepo` can treat them interchangeably:

```python
# both crawlers return this shape:
{"files": {"main.py": "...code...", "nodes.py": "..."}}
```

A dictionary where each key is a file path and each value is that file's text. Everything else — GitHub API calls, folder walking, `.gitignore` parsing — is hidden inside `utils/`.

### Local folders: `crawl_local_files.py`

For a local folder, the crawler first checks the directory exists, then loads `.gitignore` rules if the project has them:

```python
gitignore_path = os.path.join(directory, ".gitignore")
if os.path.exists(gitignore_path):
    with open(gitignore_path, encoding="utf-8-sig") as f:
        patterns = f.readlines()
    gitignore_spec = pathspec.PathSpec.from_lines("gitwildmatch", patterns)
```

Think of `.gitignore` as a note from the project owner on the shelf: "Please ignore these folders." The `pathspec` library reads that note so the crawler respects it, just like Git itself would.

Then it walks the folder tree with `os.walk`, skipping excluded directories early so it doesn't waste time descending into them. For each remaining file, it checks the filters and reads only the survivors:

```python
if max_file_size and os.path.getsize(filepath) > max_file_size:
    continue  # too big, skip like an oversized book
with open(filepath, encoding="utf-8-sig") as f:
    files_dict[relpath] = f.read()
```

If a file is excluded, ignored, or too big, it is simply skipped. If it passes every filter, its text is stored under its relative path.

### GitHub repos: `crawl_github_files.py`

For a remote repo, the crawler has two ways to fetch, chosen automatically:

- **SSH-style URLs** (`git@...` or ending in `.git`): clone the repo into a temporary folder, then walk it exactly like a local folder.
- **Normal `https://github.com/...` URLs**: talk to the GitHub API, recurse through directories, and download each file's raw text. A token header is added when you provide one, which unlocks private repos and raises rate limits.

Advanced URLs like `.../tree/main/subfolder` are also understood — the crawler can fetch just one branch or subfolder. You don't need to master that now; the key point is that the same filtering promise applies. The include check looks like this:

```python
def should_include_file(file_path, file_name):
    if not include_patterns:
        return True  # no include list = keep everything
    return any(fnmatch.fnmatch(file_name, p) for p in include_patterns)
```

In other words: if you gave no include list, keep everything (subject to excludes and size). If you did, a file must match at least one pattern. Oversized files are skipped here too, before downloading whenever possible.

## Why a List of Tuples?

By the end of `post()`, `shared["files"]` looks like this:

```python
shared["files"] = [
    ("main.py", "...code..."),
    ("nodes.py", "...code..."),
]
print(shared["files"][1][0])  # "nodes.py"
```

A list gives every file a stable number — `0`, `1`, `2`, and so on. Later workers can refer to files by that number, which is exactly what [Core Abstraction Identification](05_core_abstraction_identification.md) does when it asks the LLM "which files belong to this concept?" A plain dictionary has no such numbering, so `FetchRepo`'s small conversion step makes the rest of the tutorial much easier.

## Summary

In this chapter you learned:

- **`FetchRepo`** is the librarian: it gathers raw code before any teaching happens, so later LLM steps only see useful, manageable text.
- It decides between **remote and local** — `crawl_github_files` for a `repo_url`, `crawl_local_files` for a `local_dir` — and derives a `project_name` if you didn't provide one.
- Both crawlers in `utils/` respect **include patterns, exclude patterns, and a maximum file size**; the local crawler also respects **`.gitignore`** rules.
- Both return a **path-to-content dictionary**, which `FetchRepo` converts into a **list of `(path, content)` tuples** stored as `shared["files"]`.
- Like a librarian ignoring oversized and irrelevant books, it protects every later step from wasted tokens and confusing clutter.

Now that the librarian has delivered a neat stack of books, the next workers will need to *talk to an AI* about them. Continue to [LLM Client Abstraction](04_llm_client_abstraction.md) to see how this project makes those conversations safe, cacheable, and easy to change.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
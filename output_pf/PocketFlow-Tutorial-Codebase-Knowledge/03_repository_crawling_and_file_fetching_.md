# Chapter 3: Repository Crawling and File Fetching

In [Flow Orchestration and Shared State](02_flow_orchestration_and_shared_state_.md), we followed Maya's `shared` clipboard from worker to worker. Now we meet the very first runner on that relay team: `FetchRepo`.

Maya ran one simple command in [CLI Entry Point and Configuration](01_cli_entry_point_and_configuration_.md):

```bash
python main.py --dir ./my-shop
```

But later AI steps cannot magically see the files on Maya's laptop. Someone has to gather all the source material first — before any AI thinking happens.

That someone is the librarian.

## Maya's Problem: An Empty Bookshelf

Imagine the later AI workers are friendly tutors sitting at an empty desk. They are ready to explain Maya's shop app, but they have no books to read from.

`FetchRepo`'s job is to fill that desk:

1. Look at Maya's clipboard: did she give a local folder or a GitHub URL?
2. Visit that place and collect the relevant files.
3. Skip junk: tests, virtual environments, logs, huge files, and files Maya herself told Git to ignore.
4. Hand back a clean, indexed list that every later node can safely use.

Like a librarian collecting only relevant books from shelves and ignoring oversized or forbidden ones, this step creates the source material for the whole tutorial.

`FetchRepo` itself does **no AI thinking**. It only gathers. That separation keeps it fast, predictable, and easy to test.

## Meet FetchRepo, the Librarian

In `nodes.py`, `FetchRepo` follows the same rhythm you learned in Chapter 2:

| Step | Librarian version |
|---|---|
| `prep` | Read the clipboard: where is the code, and what are the rules? |
| `exec` | Go and collect the files |
| `post` | Write the collected list back to the clipboard |

Here is the whole visit in one picture:

```mermaid
sequenceDiagram
    participant S as shared
    participant FR as FetchRepo
    participant C as Crawler
    S->>FR: prep reads source + patterns
    FR->>C: crawl_local_files or crawl_github_files
    C-->>FR: {path: content} mapping
    FR->>S: post writes shared["files"]
```

Notice the delegation. `FetchRepo` does not walk folders itself. It hands the heavy lifting to one of two helper utilities in the `utils/` folder:

- `utils/crawl_local_files.py` — for a folder on your own computer
- `utils/crawl_github_files.py` — for a GitHub repository on the internet

Same librarian, two kinds of library visits.

### Step 1: `prep` — Read the Clipboard and Tidy the Name

`prep` receives `shared`, which `main.py` already filled with Maya's choices: `repo_url`, `local_dir`, `github_token`, `include_patterns`, `exclude_patterns`, and `max_file_size`.

First, if Maya did not give a project name with `-n`, `FetchRepo` invents one from the source:

```python
if not project_name:
    if repo_url:
        project_name = repo_url.split("/")[-1].replace(".git", "")
    else:
        project_name = os.path.basename(os.path.abspath(local_dir))
    shared["project_name"] = project_name
```

In plain English: for a GitHub URL, take the last piece and remove `.git`. For a local folder, take the folder's name. So `./my-shop` becomes `my-shop`, and `https://github.com/maya/my-shop.git` also becomes `my-shop`.

Then `prep` bundles only what `exec` needs:

```python
return {
    "repo_url": repo_url,
    "local_dir": local_dir,
    "token": shared.get("github_token"),
    "include_patterns": shared["include_patterns"],
    "exclude_patterns": shared["exclude_patterns"],
    "max_file_size": shared["max_file_size"],
}
```

Notice `use_relative_paths=True` is added in the real code. That means paths will look like `shop/models.py`, not `/home/maya/my-shop/shop/models.py`. Short, clean paths are much nicer for later AI steps to read.

### Step 2: `exec` — Pick the Right Helper

This is the heart of the chapter. `FetchRepo` checks which door Maya chose:

```python
result = crawl_github_files(
    repo_url=prep_res["repo_url"],
    token=prep_res["token"],
    include_patterns=prep_res["include_patterns"],
    exclude_patterns=prep_res["exclude_patterns"],
    max_file_size=prep_res["max_file_size"],
    use_relative_paths=True,
)
```

If she gave a GitHub URL, the librarian travels to a remote library. The token — from `-t` or the `GITHUB_TOKEN` environment variable — is passed along to avoid rate limits.

```python
result = crawl_local_files(
    directory=prep_res["local_dir"],
    include_patterns=prep_res["include_patterns"],
    exclude_patterns=prep_res["exclude_patterns"],
    max_file_size=prep_res["max_file_size"],
    use_relative_paths=True,
)
```

If she gave a local folder, the librarian walks shelves in the same building. No token needed.

Both helpers return a dictionary with the same key, `"files"`, whose value is a path-to-content mapping. That shared shape is deliberate: `FetchRepo` does not need to care which helper ran.

Then `exec` tidies the result into a list:

```python
files_list = list(result.get("files", {}).items())
if len(files_list) == 0:
    raise ValueError("Failed to fetch files")
print(f"Fetched {len(files_list)} files.")
return files_list
```

A dictionary like `{"main.py": "..."}` becomes a list of `(path, content)` tuples. If the list is empty, the librarian came back empty-handed, so we stop with an error instead of letting later AI steps invent a tutorial about nothing.

For Maya, the input might look like this:

```python
shared = {
    "repo_url": None,
    "local_dir": "./my-shop",
    "include_patterns": {"*.py", "*.md"},
    "exclude_patterns": {"*tests/*", ".git/*"},
    "max_file_size": 100000,
}
```

And after `FetchRepo` runs, that clipboard box is filled:

```python
shared["files"] = [
    ("main.py", "from shop.models import Product ..."),
    ("shop/models.py", "class Product: ..."),
    ("README.md", "# My Shop ..."),
]
```

Her `tests/test_models.py` was excluded, a giant `data/big.json` over 100KB was skipped, and `.venv/` was never walked. Only useful books made it to the desk.

### Step 3: `post` — Write Back to the Clipboard

```python
def post(self, shared, prep_res, exec_res):
    shared["files"] = exec_res
```

That is all. The baton now carries real code to the next runner, who will look for the core ideas in [Core Abstraction Identification](04_core_abstraction_identification_.md).

## The Librarian's Rules: Three Bouncers at the Door

Both helpers obey the same rules from `main.py`. Think of them as bouncers checking every book:

```mermaid
flowchart TD
    A["Walk every file"] --> B{"Excluded or gitignored?"}
    B -->|yes| X["Skip"]
    B -->|no| C{"Matches include?"}
    C -->|no| X
    C -->|yes| D{"Too big?"}
    D -->|yes| X
    D -->|no| E["Read and keep"]
```

- **Include patterns** are a whitelist, like `*.py` or `*.md`. A pattern is matched with Python's `fnmatch` tool, which understands `*` as "anything".
- **Exclude patterns** are a blacklist, like `*tests/*` or `.git/*`. If a file matches, it is skipped even if it was included.
- **Maximum file size** protects later steps. A 50MB log file would waste time, money, and AI attention. The default limit from Chapter 1 is about 100KB.

On top of those, local crawling also respects `.gitignore` — Maya's own list of files Git should ignore, such as build output or secret `.env` files.

## Helper 1: `crawl_local_files` — Walking Maya's Shelves

This helper lives in `utils/crawl_local_files.py`. Its main tool is `os.walk`, a Python helper that visits every folder and file under a directory, shelf by shelf.

First, it loads `.gitignore` if one exists:

```python
gitignore_path = os.path.join(directory, ".gitignore")
if os.path.exists(gitignore_path):
    with open(gitignore_path, encoding="utf-8-sig") as f:
        patterns = f.readlines()
    gitignore_spec = pathspec.PathSpec.from_lines(
        "gitwildmatch", patterns
    )
```

The `pathspec` library translates `.gitignore` lines into rules we can test with `match_file`. If the file cannot be read, the helper prints a warning and continues without it, rather than crashing.

Next, it prunes whole folders early — no point walking into a forbidden section:

```python
for root, dirs, files in os.walk(directory):
    for d in list(dirs):
        if matches_gitignore_or_exclude(d):
            dirs.remove(d)  # prune early, save time
```

Removing a folder from `dirs` tells `os.walk` to never descend into it. This is how `.venv/` or `node_modules/` disappear quickly.

Finally, each remaining file is checked, then read:

```python
if excluded or not included:
    continue  # pattern or .gitignore said no
if max_file_size and os.path.getsize(filepath) > max_file_size:
    continue  # too big to be useful
with open(filepath, encoding="utf-8-sig") as f:
    files_dict[relpath] = f.read()
```

The helper prints friendly progress like `Progress: 12/40 (30%) shop/models.py [processed]`, and if one file cannot be read, it warns and skips just that file. At the end it returns `{"files": files_dict}`, where each key is the relative path and each value is the file's text.

## Helper 2: `crawl_github_files` — Visiting a Remote Library

This helper in `utils/crawl_github_files.py` does the same job, but the shelves are on GitHub's computers, not Maya's. That makes it more complex.

### Case A: An SSH URL

If the URL starts with `git@` or ends with `.git`, there is a shortcut: clone the repo into a temporary folder, then walk it like a local folder.

```python
if repo_url.startswith("git@") or repo_url.endswith(".git"):
    with tempfile.TemporaryDirectory() as tmp:
        git.Repo.clone_from(repo_url, tmp)
        # then walk tmp like a local folder
```

The temporary folder is automatically deleted afterwards. Simple and private.

### Case B: A Normal `https://github.com/...` URL

Otherwise, the helper parses the URL into owner and repo:

```python
parsed_url = urlparse(repo_url)
path_parts = parsed_url.path.strip("/").split("/")
owner = path_parts[0]  # who owns it
repo = path_parts[1]   # which repo
```

So `https://github.com/maya/my-shop` becomes owner `maya`, repo `my-shop`. It also understands fancier URLs containing `/tree/<branch-or-commit>/<subfolder>`, figuring out where to start crawling. A token, if given, is sent in the request headers.

Then it repeatedly asks the GitHub API for folder contents. The decision for each item uses a small helper:

```python
def should_include_file(file_path, file_name):
    include_file = any(
        fnmatch.fnmatch(file_name, p) for p in include_patterns
    ) if include_patterns else True
    if exclude_patterns and include_file:
        excluded = any(fnmatch.fnmatch(file_path, p) for p in exclude_patterns)
        return not excluded
    return include_file
```

Include patterns are matched against the file name, like `models.py`. Exclude patterns are matched against the full path, like `tests/test_models.py`.

The fetching loop itself is a simple idea, repeated recursively:

```python
for item in contents:
    if item["type"] == "file":
        # check pattern + size, then download text
        files[rel_path] = download(item)
    elif item["type"] == "dir":
        if not dir_excluded(item_path):
            fetch_contents(item_path)  # recurse
```

For a file, it checks pattern and size, then downloads the text — usually via `download_url`, with a fallback that decodes base64 content. For a folder, it recurses into it, unless an exclude pattern says skip the whole branch. If GitHub says "rate limit exceeded", it waits until the limit resets and tries again. Helpful errors are printed for 404s, hinting that a private repo needs a token.

It returns the same `{"files": {...}}` shape, plus extra `stats` about what was downloaded or skipped. `FetchRepo` only needs the files.

| | `crawl_local_files` | `crawl_github_files` |
|---|---|---|
| Source | Folder on disk | GitHub API, or a temp clone |
| Walking | `os.walk` | Recursive API calls |
| Extra rule | `.gitignore` via `pathspec` | Token, branch/commit parsing, rate-limit waits |
| Returns | `{"files": {path: content}}` | `{"files": {...}, "stats": {...}}` |

## End-to-End: Maya's Run

1. `main.py` fills `shared` with `local_dir="./my-shop"` and the default patterns.
2. The Flow calls `FetchRepo`. Its `prep` derives the name `my-shop`.
3. Its `exec` sees no `repo_url`, so it calls `crawl_local_files`.
4. That helper loads `.gitignore`, prunes `.venv/` and `.git/`, skips tests and oversized files, and reads the rest.
5. `FetchRepo` converts the mapping to a list of `(path, content)` tuples and writes it to `shared["files"]`.

If Maya had instead passed `--repo https://github.com/maya/my-shop`, only step 3 would change: `crawl_github_files` would do the visiting. Everything after that is identical.

## Conclusion

You now understand the librarian step:

- `FetchRepo` in `nodes.py` reads `shared` in `prep`, delegates in `exec`, and writes `shared["files"]` in `post`
- It derives a project name when none was given, and always asks for relative paths
- `crawl_local_files` walks disk with `os.walk`, respects `.gitignore`, and prunes excluded folders early
- `crawl_github_files` handles SSH clones or parses GitHub URLs, recurses through the API, and respects the same patterns and size limits
- Both return a path-to-content mapping, which `FetchRepo` turns into a clean list of `(path, content)` tuples

No AI has thought yet — but now the desk is full of the right books, and only the right books.

Next, in [Core Abstraction Identification](04_core_abstraction_identification_.md), we will meet the second runner and watch it read those books to find the project's core ideas.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
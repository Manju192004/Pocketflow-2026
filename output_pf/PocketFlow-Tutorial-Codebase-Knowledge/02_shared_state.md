# Chapter 2: Shared State

Welcome back! In [Tutorial Flow Orchestration](01_tutorial_flow_orchestration.md), we built the assembly line and connected the workers with `>>`. But we left one big question unanswered: **how does each worker pass its work to the next worker?**

They do not call each other directly. They all share one notebook.

## The Problem: Workers Need to Share Results

Imagine the central use case from Chapter 1:

```bash
python main.py --repo https://github.com/example/demo
```

`FetchRepo` finds the files. The next worker needs those files to find the important concepts. The worker after that needs those concepts to understand how they relate. And so on, until the final worker saves the tutorial.

If every worker phoned the next worker directly, the code would become a tangled mess. Instead, this project uses **shared state**: one Python dictionary named `shared`, passed to every node.

Think of it like a shared notebook on a classroom table, or a clipboard passed down an assembly line. Each worker reads the notes they need, adds their own page, and passes the notebook onward.

## Meet `shared`: One Dictionary for Everyone

A Python **dictionary** is like a notebook with labeled pages. Each label is a key, such as `"files"`, and each page holds a value.

`main.py` creates this notebook once, before the Flow starts. First, it fills in the *inputs* — the settings you chose:

```python
shared = {
    "repo_url": args.repo,
    "local_dir": args.dir,
    "project_name": args.name,
    "language": args.language,
    "use_cache": not args.no_cache,
    # patterns, token, max size...
}
```

These are inputs from the command line: which repo or folder to crawl, what to call the project, which language to write in, and whether to cache LLM answers. In the real `main.py` there are a few more inputs too, like `github_token`, `output_dir`, `include_patterns`, and `max_file_size`, all shown here as a comment to keep the example small.

Notice that `project_name` can be `None` at first. If you do not provide a name, `FetchRepo` will guess one from the repo URL or folder name and fill it in later.

Next, `main.py` adds empty placeholders for the *outputs* that workers will create:

```python
# placeholders inside the same dict
"files": [],
"abstractions": [],
"relationships": {},
"chapter_order": [],
"chapters": [],
"final_output_dir": None,
```

These are blank pages reserved in advance. `"files"` will become a list of `(path, content)` pairs, `"relationships"` will become a small dictionary, and `"final_output_dir"` starts as `None` because nobody knows the output folder yet. Creating the placeholders up front makes the whole journey easy to see: the notebook starts mostly empty and ends completely full.

## The Journey: The Notebook Fills Up Page by Page

Here is the big picture. The same notebook enters the assembly line, and each worker adds one new page:

```mermaid
flowchart LR
    S1["shared: inputs only"]
    A["FetchRepo adds files"]
    B["Later nodes add results"]
    S2["shared: inputs + outputs"]
    S1 --> A --> B --> S2
```

The notebook starts with only inputs, `FetchRepo` adds the `files` page, the later nodes add their results, and the notebook that comes out the other end contains both inputs and outputs.

Here is who reads and writes what, step by step. `FetchRepo` is covered in [Repository Crawling](03_repository_crawling.md), the LLM-powered steps use the helper described in [LLM Client Abstraction](04_llm_client_abstraction.md), and the rest each have their own chapter linked in the table notes below.

| Node | Reads from `shared` | Writes to `shared` |
|---|---|---|
| `FetchRepo` | `repo_url`, `local_dir`, patterns | `files` |
| `IdentifyAbstractions` | `files`, `project_name`, `language`, `use_cache` | `abstractions` |
| `AnalyzeRelationships` | `abstractions`, `files`, `project_name` | `relationships` |
| `OrderChapters` | `abstractions`, `relationships`, `project_name` | `chapter_order` |
| `WriteChapters` | `chapter_order`, `abstractions`, `files` | `chapters` |
| `CombineTutorial` | `relationships`, `chapter_order`, `abstractions`, `chapters` | `final_output_dir` |

Notice the pattern: each worker mostly reads pages written by earlier workers, then writes exactly one main new page. That is why the order from [Tutorial Flow Orchestration](01_tutorial_flow_orchestration.md) matters — `IdentifyAbstractions` can only read `files` if `FetchRepo` has already run.

The later rows map to [Core Abstraction Identification](05_core_abstraction_identification.md), [Relationship Analysis](06_relationship_analysis.md), [Chapter Ordering](07_chapter_ordering.md), [Chapter Writing](08_chapter_writing.md), and [Tutorial Assembly and Output](09_tutorial_assembly_and_output.md). One small special case: `WriteChapters` is a *BatchNode* that writes many chapters, but it still follows the same idea — its `post()` writes the finished list to `shared["chapters"]` once at the end.

## How a Worker Uses the Notebook: `prep` → `exec` → `post`

Every node in `nodes.py` follows the same three-step rhythm. Think of two small trays carried *inside* one worker, while the notebook sits on the shared table:

1. **`prep(shared)` — read the notebook.** The worker looks up the pages it needs and packs them onto a tray called `prep_res`.
2. **`exec(prep_res)` — do the work.** The worker crawls files or calls an LLM using only that tray. It returns a finished tray called `exec_res` and does *not* write in the notebook directly.
3. **`post(shared, prep_res, exec_res)` — write back.** The worker writes its result onto a notebook page, then the Flow passes the notebook to the next worker.

This separation is helpful for retries. If `exec()` fails and PocketFlow tries again, the notebook has not been half-written yet.

Here is that conversation in a simple diagram:

```mermaid
sequenceDiagram
    participant M as main.py
    participant F as Flow
    participant A as FetchRepo
    participant B as IdentifyAbstractions
    M->>F: run(shared)
    F->>A: prep(shared), then post writes files
    F->>B: prep(shared), then post writes abstractions
```

`main.py` creates the notebook and calls `run(shared)` once. After that, the Flow automatically passes the *same* dictionary object to each node. No worker ever calls the next worker — the Flow is the only one moving the notebook along.

### Step 1: `prep()` reads what it needs

Let's follow `FetchRepo`, the first worker, in `nodes.py`:

```python
def prep(self, shared):
    repo_url = shared.get("repo_url")
    local_dir = shared.get("local_dir")
    # ... include/exclude patterns, token ...
    return {"repo_url": repo_url, "local_dir": local_dir}
```

`prep()` only reads from `shared` and returns a small tray for `exec()`. It uses `shared.get(...)` for values that might be missing, and direct `shared["..."]` lookups for required settings like the file patterns, so mistakes show up early.

### Step 2: `exec()` does the real work

```python
def exec(self, prep_res):
    # crawl_github_files(...) or crawl_local_files(...)
    files_list = [...]  # simplified result
    return files_list
```

`exec()` receives only the tray from `prep()`. In the real code, `FetchRepo` crawls a GitHub repo if `repo_url` exists, otherwise it crawls a local folder, and returns a list of `(path, content)` tuples. Crucially, `exec()` does not touch `shared` at all.

### Step 3: `post()` writes the result back

```python
def post(self, shared, prep_res, exec_res):
    shared["files"] = exec_res
```

This one line is the whole handoff. The result tray becomes the `"files"` page in the notebook, and the next worker will read it in its own `prep()`.

The same one-line pattern repeats everywhere: `IdentifyAbstractions` writes `shared["abstractions"]`, `AnalyzeRelationships` writes `shared["relationships"]`, `OrderChapters` writes `shared["chapter_order"]`, and `CombineTutorial` writes `shared["final_output_dir"]`.

### Reading optional settings safely

LLM-powered nodes also read settings like language and caching. They use `.get()` with a default, so they still work even if a key is missing:

```python
language = shared.get("language", "english")
use_cache = shared.get("use_cache", True)
max_num = shared.get("max_abstraction_num", 10)
```

`main.py` normally sets these from the command line, but the defaults make each node forgiving and easy to test on its own.

## Why This Design Is Nice

- **No direct calls between workers.** Nodes never phone each other, so you can reorder, replace, or add a worker by only changing the connections in `flow.py`.
- **The order lives in one place.** The Flow definition decides who runs next, not the workers themselves.
- **Easy to debug.** At any moment you can print `shared` and see exactly how far the tutorial has progressed.
- **Retry-safe.** Because only `post()` writes to the notebook, a failed `exec()` does not leave half-finished results behind.
- **Simple to extend.** A new worker just reads the pages it needs in `prep()` and adds one new page in `post()`.

It is the clipboard idea again: workers focus on their own job, and the clipboard carries the shared story forward.

## See It End to End

So the full lifecycle is short. `main.py` builds the notebook, the Flow runs, and afterwards the *same* dictionary has been filled in:

```python
tutorial_flow.run(shared)
print(shared["final_output_dir"])
# output/demo
print(len(shared["chapters"]))
# 7
```

Before the run, `shared` held inputs and empty placeholders. After the run, it holds everything: the files that were crawled, the abstractions that were found, the relationships, the chapter order, the finished chapters, and where they were saved. The input notebook became the output notebook.

## Summary

In this chapter you learned:

- **Shared state** is a single Python dictionary named `shared`, created in `main.py` and passed through every node.
- It starts with **inputs** like `repo_url`, `local_dir`, `project_name`, `language`, and `use_cache`, plus **empty placeholders** for outputs.
- Each node follows **`prep()` reads → `exec()` works → `post()` writes back**, so results land in `shared` in one clean step.
- Each worker adds one main page: `files`, `abstractions`, `relationships`, `chapter_order`, `chapters`, then `final_output_dir`.
- Nodes never call each other directly — PocketFlow's Flow passes the same notebook from worker to worker, like a clipboard down an assembly line.

Next, we will follow the first worker and watch it fill in the very first page. Continue to [Repository Crawling](03_repository_crawling.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
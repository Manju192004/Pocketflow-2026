# Chapter 5: Core Abstraction Identification

Welcome back! In [LLM Client Abstraction](04_llm_client_abstraction.md), we learned how to talk safely to an AI. Now the next worker is ready to ask its first big question.

If you need a refresher on where this worker sits in the assembly line, revisit [Tutorial Flow Orchestration](01_tutorial_flow_orchestration.md). `IdentifyAbstractions` is the second worker, right after the librarian in [Repository Crawling](03_repository_crawling.md).

## The Problem: A Pile of Files Is Not a Tutorial

Here is our central use case again:

```bash
python main.py --repo https://github.com/example/demo
```

That one line is enough, because after [Repository Crawling](03_repository_crawling.md) finishes, `shared["files"]` contains text from every relevant file.

But a beginner does not know what matters in that pile. Is `main.py` important? Are there 3 big ideas or 30 small ones? Which files belong together?

We need a teacher. Imagine a teacher receives a whole textbook on the first day. Before teaching anything, the teacher skims everything and picks the key topics a beginner must learn: "Chapter idea 1 is this, idea 2 is that."

`IdentifyAbstractions` is that teacher. It is the first *thinking* step:

1. Number every file, like numbering textbook pages
2. Ask the LLM: "What are the 5 to 10 core ideas here?"
3. Check the answer very strictly before trusting it

## The Big Picture

```mermaid
flowchart LR
    A["shared files"] --> B["prep: number files"]
    B --> C["exec: prompt + call_llm"]
    C --> D{"valid YAML?"}
    D -->|yes| E["shared abstractions"]
    D -->|no| F["raise -> retry"]
```

In plain English: `prep()` prepares a numbered stack of books, `exec()` asks the LLM and checks its homework, and `post()` writes the accepted answer into the shared notebook from [Shared State](02_shared_state.md).

## A Dummy Example, Start to Finish

```mermaid
sequenceDiagram
    participant F as Flow
    participant IA as IdentifyAbstractions
    participant S as shared
    participant L as call_llm
    F->>IA: prep(shared)
    IA->>L: prompt with numbered files
    L-->>IA: YAML response
    IA->>S: post writes abstractions
```

Step by step:

1. The Flow passes `shared` to `IdentifyAbstractions`.
2. `prep()` numbers the files and builds one big context string.
3. `exec()` sends that context to `call_llm` and gets YAML back.
4. `exec()` validates every name, description, and file number.
5. `post()` saves the clean list as `shared["abstractions"]` for [Relationship Analysis](06_relationship_analysis.md).

## What Goes In, What Comes Out

Before this worker runs, the notebook already has the files from earlier steps:

```python
shared = {
    "files": [("main.py", "..."), ("nodes.py", "...")],
    "project_name": "demo",
    "language": "english",
    "use_cache": True,
    "max_abstraction_num": 10,
}
```

This is the input. `files` is required, `project_name` is used in the prompt, and the last three keys have safe defaults if missing, just like in [Shared State](02_shared_state.md).

After a successful run, one new page appears:

```python
shared["abstractions"] = [
    {"name": "Tutorial Flow", "description": "Like an assembly line...", "files": [0, 1]},
    {"name": "Shared State", "description": "Like a shared notebook...", "files": [1]},
]
```

This is the output. Each abstraction is a small dictionary with a beginner-friendly `name`, a `description`, and `files` — a clean list of file numbers. Later workers only need those numbers to fetch the right code again.

## Under the Hood Part 1: `prep()` — Number Every Book

### Step 1: Read what you need

```python
files_data = shared["files"]
project_name = shared["project_name"]
language = shared.get("language", "english")
use_cache = shared.get("use_cache", True)
max_abstraction_num = shared.get("max_abstraction_num", 10)
```

`prep()` only reads the notebook and packs a tray for `exec()`. Required values use `shared["..."]`, optional settings use `.get(...)` with defaults, so mistakes show up early but missing optional settings do not crash the run.

### Step 2: Build one large context string

```python
def create_llm_context(files_data):
    context = ""
    file_info = []
    for i, (path, content) in enumerate(files_data):
        entry = f"--- File Index {i}: {path} ---\n{content}\n\n"
        context += entry
        file_info.append((i, path))
    return context, file_info
```

Think of this as photocopying the whole textbook into one long document, with a header before each file. `enumerate` gives every file its number: `0`, `1`, `2`, and so on. That numbered header is crucial — later the LLM can answer "files 0 and 3" instead of copying long paths.

### Step 3: Make a short file listing for the prompt

```python
file_listing_for_prompt = "\n".join(
    [f"- {idx} # {path}" for idx, path in file_info]
)
```

This creates a tiny table of contents like `- 0 # main.py` and `- 1 # nodes.py`. The format `idx # path` becomes the secret handshake for the whole chapter. It is short for the LLM, readable for humans, and easy to parse later.

`prep()` then returns a tray containing the big `context`, that listing, the file count, the project name, the language, the cache flag, and `max_abstraction_num`.

## Under the Hood Part 2: `exec()` — Ask the Teacher Question

### Step 1: Add a language instruction if needed

```python
if language.lower() != "english":
    language_instruction = (
        f"IMPORTANT: Write name/description in **{language.capitalize()}**."
    )
```

If you asked for a tutorial in, say, Spanish, the names and descriptions should come back in Spanish. In English this stays empty, so nothing extra is sent.

### Step 2: Build the prompt

```python
prompt = f"""
For the project `{project_name}`:
Codebase Context:
{context}
Identify the top 5-{max_abstraction_num} core abstractions.
"""
```

This is a simplified version of the real prompt. The real one also asks for a beginner-friendly description of about 100 words with a simple analogy, and for `file_indices` for each idea. In other words: "Teacher, skim this textbook and pick the topics a newcomer must learn first."

### Step 3: Show the LLM the exact answer format

```yaml
- name: |
    Query Processing
  description: |
    Like a central dispatcher routing requests.
  file_indices:
    - 0 # main.py
    - 3 # nodes.py
```

This example teaches the LLM the shape we expect: a YAML list, each item with `name`, `description`, and `file_indices` in the `idx # path` format. Asking for a familiar format makes a valid answer much more likely.

### Step 4: Call the LLM

```python
response = call_llm(prompt, use_cache=(use_cache and self.cur_retry == 0))
```

This is the one simple call from [LLM Client Abstraction](04_llm_client_abstraction.md). The `self.cur_retry == 0` part means "use the cache only on the first try." If this attempt fails validation and PocketFlow retries, the retry gets a fresh answer instead of replaying the same cached mistake.

## Under the Hood Part 3: `exec()` — Strictly Check the Answer

LLMs are creative. They might forget a key, invent file `99`, or return friendly prose instead of YAML. If we trusted a bad answer, every later chapter would break in confusing ways.

So this node checks like a strict teacher with a red pen. Any problem raises `ValueError`, and PocketFlow automatically retries — see [Tutorial Flow Orchestration](01_tutorial_flow_orchestration.md).

### Step 1: Extract and parse the YAML

```python
yaml_str = response.strip().split("```yaml")[1].split("```")[0].strip()
abstractions = yaml.safe_load(yaml_str)
if not isinstance(abstractions, list):
    raise ValueError("LLM Output is not a list")
```

The LLM was asked to wrap its answer in a ```` ```yaml ```` block. This code pulls out just that block and parses it. If the result is not a list, we stop immediately.

### Step 2: Check keys and types

```python
if not isinstance(item, dict) or not all(k in item for k in ["name", "description", "file_indices"]):
    raise ValueError(f"Missing keys: {item}")
if not isinstance(item["name"], str):
    raise ValueError("Name is not a string")
if not isinstance(item["description"], str):
    raise ValueError("Description is not a string")
if not isinstance(item["file_indices"], list):
    raise ValueError("file_indices is not a list")
```

Every item must be a dictionary with exactly the expected fields, and each field must be the right type: text, text, and a list. No guessing, no silent fixes.

### Step 3: Parse each file index

```python
if isinstance(idx_entry, int):
    idx = idx_entry
elif isinstance(idx_entry, str) and "#" in idx_entry:
    idx = int(idx_entry.split("#")[0].strip())
else:
    idx = int(str(idx_entry).strip())
```

The LLM might answer `2`, `"2"`, or `"2 # nodes.py"`. This small block handles all three kindly by taking the number before the `#`. The path after `#` is just a helpful comment for humans.

### Step 4: Check the number is in range

```python
if not (0 <= idx < file_count):
    raise ValueError(
        f"Invalid file index {idx}. Max is {file_count - 1}."
    )
```

If there are 12 files, valid numbers are `0` to `11`. File `99` means the LLM hallucinated, so we reject it and let the retry try again.

### Step 5: Clean up and rename

```python
item["files"] = sorted(list(set(validated_indices)))
validated_abstractions.append({
    "name": item["name"],
    "description": item["description"],
    "files": item["files"],
})
```

`set(...)` removes duplicates, `sorted(...)` makes the order predictable, and we rename `file_indices` to the shorter `files`. The final list contains only clean data that later workers can trust.

## Under the Hood Part 4: `post()` — Write the Notebook Page

```python
def post(self, shared, prep_res, exec_res):
    shared["abstractions"] = exec_res
```

This is the same one-line handoff from [Shared State](02_shared_state.md). Only `post()` writes to the notebook, so a failed `exec()` never leaves half-finished results behind.

## Why This Design Is Nice

- **Numbers make referencing cheap and safe.** The LLM answers with small integers, and later steps can look up content by index instead of trusting long path strings.
- **Strict validation protects the whole Flow.** Bad YAML fails here, loudly, and triggers a retry — instead of crashing later in [Chapter Ordering](07_chapter_ordering.md) or [Chapter Writing](08_chapter_writing.md).
- **The format is human-readable.** `0 # main.py` works for the LLM, for validation code, and for you reading the log files.
- **Language and cache settings are respected.** The same node can produce English or translated tutorials, and reruns can reuse good answers.

It is the teacher analogy again: skim everything once, pick the key topics, write them down clearly, and double-check the list before the next lesson begins.

## Summary

In this chapter you learned:

- **`IdentifyAbstractions`** is the first thinking worker, like a teacher skimming a textbook to pick key topics for a beginner.
- Its **`prep()`** numbers every file, builds one large context string, and creates a `- idx # path` listing for the prompt.
- Its **`exec()`** asks the LLM for 5 to `max_abstraction_num` abstractions, each with a `name`, a beginner-friendly `description`, and `file_indices`.
- It then **strictly validates** the YAML: it must be a list of dictionaries with the right types and in-range indices, which are deduplicated and sorted.
- Invalid output raises an error so PocketFlow can retry, and **`post()`** writes the clean result to `shared["abstractions"]`.

Now that we know *what* the important ideas are, the next worker will ask how those ideas connect to each other. Continue to [Relationship Analysis](06_relationship_analysis.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
# Chapter 6: Relationship Analysis

Welcome back! In [Core Abstraction Identification](05_core_abstraction_identification.md), a teacher skimmed the whole codebase and picked the key topics a beginner must learn. Now we have a list of important ideas — but a list alone is not a map.

If you need a refresher on where this worker sits, revisit [Tutorial Flow Orchestration](01_tutorial_flow_orchestration.md). `AnalyzeRelationships` is the third worker, right after `IdentifyAbstractions`.

## The Problem: A Flat List Is Not a Tutorial

Here is our central use case again:

```bash
python main.py --repo https://github.com/example/demo
```

After the previous step, `shared["abstractions"]` might look like a neat list:

- Tutorial Flow
- Shared State
- FetchRepo
- Chapter Writing

That is helpful, but a beginner still asks: *How do these connect? Which one is in charge? Which one depends on another?*

Imagine learning a city by only memorizing neighborhood names. You know "Downtown" and "Airport" exist, but you do not know the roads between them. Or imagine a family tree with only names and no lines — you cannot tell who is whose parent.

`AnalyzeRelationships` draws those roads and lines. It turns a flat list into a connected map, like a city map or a family tree, and it also writes a short beginner-friendly summary of the whole project.

## The Big Picture

```mermaid
flowchart LR
    A["shared abstractions + files"] --> B["prep: collect snippets"]
    B --> C["exec: prompt + call_llm"]
    C --> D{"valid YAML?"}
    D -->|yes| E["shared relationships"]
    D -->|no| F["raise -> retry"]
```

In plain English: `prep()` gathers only the code snippets needed for each idea, `exec()` asks the LLM for a summary and connections and checks the answer strictly, and `post()` writes the result into the shared notebook from [Shared State](02_shared_state.md).

## A Dummy Example, Start to Finish

```mermaid
sequenceDiagram
    participant F as Flow
    participant AR as AnalyzeRelationships
    participant L as call_llm
    participant S as shared
    F->>AR: prep(shared)
    AR->>L: prompt with map + snippets
    L-->>AR: YAML summary + relationships
    AR->>S: post writes relationships
```

Step by step:

1. The Flow passes `shared` to `AnalyzeRelationships`.
2. `prep()` lists every abstraction and collects the files that belong to them.
3. `exec()` sends that context to `call_llm` and asks for a summary plus labeled connections.
4. `exec()` validates every index and label, like a teacher with a red pen.
5. `post()` saves the clean result as `shared["relationships"]` for [Chapter Ordering](07_chapter_ordering.md).

## What Goes In, What Comes Out

Before this worker runs, the notebook already has the ideas and the files:

```python
shared = {
    "abstractions": [{"name": "Tutorial Flow", "files": [0, 1], ...}, ...],
    "files": [("main.py", "..."), ("nodes.py", "...")],
    "project_name": "demo",
    "language": "english",
    "use_cache": True,
}
```

`abstractions` and `files` are required. `project_name` is used in the prompt, and `language` and `use_cache` have safe defaults, just like in earlier chapters.

After a successful run, one new page appears:

```python
shared["relationships"] = {
    "summary": "A tool that turns code into tutorials...",
    "details": [
        {"from": 0, "to": 1, "label": "Manages"},
        {"from": 0, "to": 2, "label": "Uses"},
    ],
}
```

This is the output. `summary` is a short text a beginner can read first. `details` is a list of simple connections, each with `from`, `to`, and a short `label` such as "Manages" or "Uses". Later, this summary becomes the introduction in `index.md`, and these details become the arrows in its Mermaid diagram — see [Tutorial Assembly and Output](09_tutorial_assembly_and_output.md).

## Under the Hood Part 1: `prep()` — Collect Only Relevant Snippets

### Step 1: Read what you need

```python
abstractions = shared["abstractions"]
files_data = shared["files"]
project_name = shared["project_name"]
language = shared.get("language", "english")
use_cache = shared.get("use_cache", True)
num_abstractions = len(abstractions)
all_relevant_indices = set()
abstraction_info_for_prompt = []
```

`prep()` only reads the notebook and packs a tray for `exec()`. Notice `all_relevant_indices` starts as a `set()` — a set automatically removes duplicates, so the same file is not sent to the LLM twice.

### Step 2: List every abstraction and remember its files

```python
for i, abstr in enumerate(abstractions):
    indices_str = ", ".join(map(str, abstr["files"]))
    context += f"- Index {i}: {abstr['name']} (Files: [{indices_str}])\n"
    context += f"  Description: {abstr['description']}\n"
    abstraction_info_for_prompt.append(f"{i} # {abstr['name']}")
    all_relevant_indices.update(abstr["files"])
```

Think of this as writing a city directory: "Index 0: Tutorial Flow, Index 1: Shared State...". The format `0 # Tutorial Flow` is the same friendly handshake from [Core Abstraction Identification](05_core_abstraction_identification.md) — small number first for the machine, name after `#` for humans.

Meanwhile, `all_relevant_indices.update(...)` collects every file number mentioned by any abstraction into one shared pool.

### Step 3: Fetch the actual code for those files

At the top of `nodes.py` there is a small helper for this job:

```python
def get_content_for_indices(files_data, indices):
    content_map = {}
    for i in indices:
        if 0 <= i < len(files_data):
            path, content = files_data[i]
            content_map[f"{i} # {path}"] = content
    return content_map
```

It checks that each index is in range, looks up `(path, content)` in `shared["files"]`, and keys the result by `"0 # main.py"` style labels.

`prep()` uses it once, for all abstractions together:

```python
relevant_map = get_content_for_indices(
    files_data, sorted(list(all_relevant_indices))
)
file_context_str = "\n\n".join(
    f"--- File: {idx_path} ---\n{content}"
    for idx_path, content in relevant_map.items()
)
```

`sorted(...)` makes the order predictable. Sending only relevant snippets — not every file in the repo — keeps the prompt focused and cheaper, like giving the teacher only the chapters that mention our topics.

### Step 4: Pack the tray

```python
return (
    context,
    "\n".join(abstraction_info_for_prompt),
    num_abstractions, project_name, language, use_cache,
)
```

`exec()` will unpack this tray and do the thinking.

## Under the Hood Part 2: `exec()` — Ask for a Summary and a Map

### Step 1: Add a language instruction if needed

```python
if language.lower() != "english":
    language_instruction = f"IMPORTANT: Generate summary/label in **{language.capitalize()}**."
```

If you asked for a tutorial in Spanish, the `summary` and each relationship `label` should come back in Spanish. The abstraction names might already be translated from the previous step, so the prompt notes that too.

### Step 2: Build the prompt

```python
prompt = f"""
Based on abstractions from `{project_name}`:
{abstraction_listing}
Context: {context}
# ... ask for summary + relationships ...
"""
```

This is simplified. The real prompt asks for two things:

1. A **summary** of the project's purpose in a few beginner-friendly sentences, using **bold** and *italic* Markdown to highlight key ideas.
2. A list of **relationships**. For each one: `from_abstraction`, `to_abstraction`, and a brief `label` in just a few words, such as "Manages", "Inherits", or "Uses".

Two important rules are spelled out for the LLM:

- Ideally, a relationship should be backed by one abstraction actually calling or passing parameters to another. Simplify and exclude non-important connections — a map with every possible line would be spaghetti.
- **Every** abstraction must appear in at least one relationship. No orphan neighborhoods with no roads in or out.

### Step 3: Show the LLM the exact answer format

```yaml
summary: |
  A beginner-friendly explanation of the project.
relationships:
  - from_abstraction: 0 # Tutorial Flow
    to_abstraction: 1 # Shared State
    label: "Manages"
```

Asking for this familiar shape — a `summary` plus a list of `from_abstraction` / `to_abstraction` / `label` items — makes a valid answer much more likely.

### Step 4: Call the LLM

```python
response = call_llm(
    prompt, use_cache=(use_cache and self.cur_retry == 0)
)
```

This is the one simple call from [LLM Client Abstraction](04_llm_client_abstraction.md). Cache is used only on the first try, so if validation fails and PocketFlow retries, the retry gets a fresh answer instead of replaying the same mistake.

## Under the Hood Part 3: `exec()` — Strictly Check the Answer

LLMs are creative. They might forget a key, invent abstraction `99`, or make `label` a number. If we trusted a bad map, later steps would draw wrong diagrams and teach in the wrong order.

So this node checks like a strict teacher. Any problem raises `ValueError`, and PocketFlow retries automatically.

### Step 1: Extract and parse the YAML

```python
yaml_str = response.strip().split("```yaml")[1].split("```")[0].strip()
relationships_data = yaml.safe_load(yaml_str)
if not isinstance(relationships_data, dict) or not all(
    k in relationships_data for k in ["summary", "relationships"]
):
    raise ValueError("Missing 'summary' or 'relationships'")
```

The answer must be a dictionary with both keys. No summary, no map — try again.

### Step 2: Check the top-level types

```python
if not isinstance(relationships_data["summary"], str):
    raise ValueError("summary is not a string")
if not isinstance(relationships_data["relationships"], list):
    raise ValueError("relationships is not a list")
```

The summary must be readable text, and the relationships must be a list of connections.

### Step 3: Check each connection has the right keys and a text label

```python
if not isinstance(rel, dict) or not all(
    k in rel for k in ["from_abstraction", "to_abstraction", "label"]
):
    raise ValueError(f"Missing keys in relationship: {rel}")
if not isinstance(rel["label"], str):
    raise ValueError(f"label is not a string: {rel}")
```

Every relationship needs all three fields, and `label` must be a short string like `"Uses"` — that label later becomes the readable text on a diagram arrow.

### Step 4: Parse the indices and check they are in range

```python
from_idx = int(str(rel["from_abstraction"]).split("#")[0].strip())
to_idx = int(str(rel["to_abstraction"]).split("#")[0].strip())
if not (0 <= from_idx < num_abstractions and 0 <= to_idx < num_abstractions):
    raise ValueError(f"Invalid index from={from_idx}, to={to_idx}")
```

The LLM might answer `0`, `"0"`, or `"0 # Tutorial Flow"`. Taking the part before `#` handles all three. Then both numbers must point to real abstractions — if there are 6 ideas, valid numbers are `0` to `5`.

### Step 5: Convert to simple `from` / `to` / `label` dictionaries

```python
validated_relationships.append({
    "from": from_idx,
    "to": to_idx,
    "label": rel["label"],
})
```

The long LLM-friendly names `from_abstraction` and `to_abstraction` become the short keys `"from"` and `"to"` that later code prefers. Clean data in, clean data out.

Finally, `exec()` returns the pair:

```python
return {
    "summary": relationships_data["summary"],
    "details": validated_relationships,
}
```

## Under the Hood Part 4: `post()` — Write the Notebook Page

```python
def post(self, shared, prep_res, exec_res):
    shared["relationships"] = exec_res
```

This is the same one-line handoff from [Shared State](02_shared_state.md). Only `post()` writes to the notebook, so a failed `exec()` never leaves half-finished results behind.

## Where This Map Goes Next

This one page is used twice downstream:

```mermaid
flowchart LR
    R["relationships"] --> O["OrderChapters: dependency context"]
    R --> C["CombineTutorial: index.md"]
    C --> M["summary + Mermaid diagram"]
```

- In [Chapter Ordering](07_chapter_ordering.md), the summary and labeled connections tell the next worker which ideas are foundational and which depend on others — essential context for choosing a beginner-friendly teaching order.
- In [Tutorial Assembly and Output](09_tutorial_assembly_and_output.md), the summary becomes the introduction of `index.md`, and each `from` / `to` / `label` detail becomes one labeled arrow in the Mermaid diagram readers see first.

## Why This Design Is Nice

- **A map beats a list.** Beginners learn faster when they can see how ideas connect, like roads on a city map or lines on a family tree.
- **Only relevant snippets are sent.** Collecting the union of all referenced files focuses the LLM and avoids wasting tokens on unrelated code from [Repository Crawling](03_repository_crawling.md).
- **Short labels are reader-friendly.** "Manages" or "Uses" fits on a diagram arrow; a full sentence would not.
- **Strict validation protects everything downstream.** Bad indices or missing labels fail here loudly and trigger a retry, instead of corrupting the chapter order or final diagram.
- **No orphan ideas.** Requiring every abstraction to appear in at least one relationship guarantees every chapter topic is connected to the bigger story.

It is the city-map analogy again: first name the neighborhoods, then draw the roads between them, then hand the map to the tour guide who decides the visiting order.

## Summary

In this chapter you learned:

- **`AnalyzeRelationships`** turns a flat list of abstractions into a connected map, plus a beginner-friendly project summary.
- Its **`prep()`** lists each abstraction as `idx # name`, collects the union of relevant file indices, and fetches only those snippets with `get_content_for_indices`.
- Its **`exec()`** prompts the LLM for a `summary` and `relationships` with `from_abstraction`, `to_abstraction`, and a short `label`, requiring every abstraction to be connected at least once.
- It **strictly validates** the YAML — right keys, string summary and labels, and in-range indices — then converts entries to simple `{"from", "to", "label"}` dictionaries.
- Its **`post()`** writes `{"summary": ..., "details": [...]}` to `shared["relationships"]`, which later becomes the `index.md` introduction and Mermaid diagram, and gives the ordering step dependency context.

Now that we know *what* the ideas are and *how* they connect, the next worker will decide the best order to teach them in. Continue to [Chapter Ordering](07_chapter_ordering.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
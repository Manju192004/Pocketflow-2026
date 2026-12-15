# Chapter 7: Chapter Ordering

Welcome back! In [Relationship Analysis](06_relationship_analysis.md), we drew a map of how the important ideas connect. Now we have a city map — but a map is not a tour order.

If you need a refresher on where this worker sits, revisit [Tutorial Flow Orchestration](01_tutorial_flow_orchestration.md). `OrderChapters` is the fourth worker, right after `AnalyzeRelationships`.

## The Problem: A Map Is Not a Teaching Order

Here is our central use case again:

```bash
python main.py --repo https://github.com/example/demo
```

After the previous steps, `shared["abstractions"]` is a list in the order the LLM *discovered* the ideas. That might start with a low-level helper and only later mention the big picture.

A beginner cannot learn in random order. Imagine a textbook that explains advanced exercises in Chapter 1 and only introduces the basic terms in Chapter 9. Or a tour guide who takes you to a tiny back room before showing you the front door. You would be confused, even if every individual stop is interesting.

Think of a **curriculum planner** arranging textbook chapters, or a builder putting the **foundation before the roof**. Prerequisites must come before advanced topics.

`OrderChapters` is that planner. It decides the best teaching order, like arranging chapters so each new idea builds naturally on the one before it.

## The Big Picture

```mermaid
flowchart LR
    A["shared abstractions + relationships"] --> B["prep: build briefing"]
    B --> C["exec: prompt + call_llm"]
    C --> D{"perfect permutation?"}
    D -->|yes| E["shared chapter_order"]
    D -->|no| F["raise -> retry"]
```

In plain English: `prep()` builds a short, readable briefing for the LLM, `exec()` asks for an ordering and checks it very strictly, and `post()` writes the accepted order into the shared notebook from [Shared State](02_shared_state.md).

## A Dummy Example, Start to Finish

Suppose `IdentifyAbstractions` discovered these ideas in this order:

- `0 # LLM Client Abstraction` — a low-level helper
- `1 # Tutorial Flow Orchestration` — the big picture, entry point
- `2 # Shared State` — the notebook everyone uses
- `3 # Repository Crawling` — the first worker

That discovery order is not a good first lesson. A beginner should see the big picture first, then the notebook, then the first worker, and only then the helper used later.

```mermaid
sequenceDiagram
    participant F as Flow
    participant OC as OrderChapters
    participant L as call_llm
    participant S as shared
    F->>OC: prep(shared)
    OC->>L: prompt with summary + map
    L-->>OC: YAML ordered indices
    OC->>S: post writes chapter_order
```

Step by step:

1. The Flow passes `shared` to `OrderChapters`.
2. `prep()` lists the abstractions and turns the relationships into readable sentences.
3. `exec()` sends that briefing to `call_llm` and asks: "What order should we teach in?"
4. `exec()` checks that the answer is a perfect reordering — every index exactly once.
5. `post()` saves the result as `shared["chapter_order"]`, for example `[1, 2, 3, 0]`.

That list is a **permutation**: the same numbers `0, 1, 2, 3`, just reordered. Position 0 in the list becomes Chapter 1, position 1 becomes Chapter 2, and so on. Every later step follows this list instead of inventing its own order.

## What Goes In, What Comes Out

Before this worker runs, the notebook already has the ideas and the map:

```python
shared = {
    "abstractions": [{"name": "Tutorial Flow", ...}, ...],
    "relationships": {"summary": "...", "details": [...]},
    "project_name": "demo",
    "language": "english",
    "use_cache": True,
}
```

`abstractions` and `relationships` are required. `project_name` is used in the prompt, and `language` and `use_cache` have safe defaults, just like in earlier chapters.

After a successful run, one new page appears:

```python
shared["chapter_order"] = [1, 2, 0, 3]
# Chapter 1 teaches abstraction 1, Chapter 2 teaches abstraction 2...
```

This is the output. It does not contain names or text — only small integer indices. Later workers look up the name and description for each index, which keeps the handoff short and safe.

## Under the Hood Part 1: `prep()` — Build a Readable Briefing

### Step 1: Read what you need

```python
abstractions = shared["abstractions"]
relationships = shared["relationships"]
project_name = shared["project_name"]
language = shared.get("language", "english")
use_cache = shared.get("use_cache", True)
```

`prep()` only reads the notebook and packs a tray for `exec()`. Required values use `shared["..."]`, optional settings use `.get(...)` with defaults.

### Step 2: List every abstraction as `idx # name`

```python
abstraction_info_for_prompt = []
for i, a in enumerate(abstractions):
    abstraction_info_for_prompt.append(f"- {i} # {a['name']}")
abstraction_listing = "\n".join(abstraction_info_for_prompt)
```

This creates a tiny table of contents like `- 0 # LLM Client Abstraction`. The format `idx # name` is the same friendly handshake from [Core Abstraction Identification](05_core_abstraction_identification.md) and [Relationship Analysis](06_relationship_analysis.md) — small number first for the machine, name after `#` for humans.

### Step 3: Turn the summary and relationships into sentences

```python
context = f"Project Summary:\n{relationships['summary']}\n\n"
context += "Relationships (Indices refer to abstractions above):\n"
for rel in relationships["details"]:
    from_name = abstractions[rel["from"]]["name"]
    to_name = abstractions[rel["to"]]["name"]
    context += f"- From {rel['from']} ({from_name}) to {rel['to']} ({to_name}): {rel['label']}\n"
```

Numbers alone are hard for an LLM to reason about. This code translates `{"from": 1, "to": 2, "label": "Manages"}` into a readable line:

```text
- From 1 (Tutorial Flow) to 2 (Shared State): Manages
```

Now the LLM sees both the number and the name, plus the short label from the previous chapter.

If the tutorial language is not English, `prep()` also adds small notes like this:

```python
if language.lower() != "english":
    list_lang_note = f" (Names might be in {language.capitalize()})"
```

The names and summary might already be translated, so the prompt warns the LLM about that. The ordering itself is just numbers, so it needs no translation instruction of its own.

### Step 4: Pack the tray

```python
return (abstraction_listing, context,
        len(abstractions), project_name,
        list_lang_note, use_cache)
```

`exec()` will unpack this tray and do the ordering.

## Under the Hood Part 2: `exec()` — Ask "What Order Should We Teach In?"

### Step 1: Build the prompt

```python
prompt = f"""
Abstractions:
{abstraction_listing}
Context: {context}
# ... ask: best teaching order, foundational first ...
"""
```

This is simplified. The real prompt in `nodes.py` asks the key question in plain words: if you were making a tutorial for this project, what is the best order to explain these abstractions, from first to last?

It gives one clear rule:

> First explain those that are the most important or foundational, perhaps user-facing concepts or entry points. Then move to more detailed, lower-level implementation details or supporting concepts.

That is the foundation-before-roof rule from our analogy, written as an instruction for the LLM.

### Step 2: Show the exact answer format

```yaml
- 2 # FoundationalConcept
- 0 # CoreClassA
- 1 # CoreClassB (uses CoreClassA)
```

The LLM must answer with a YAML list of indices, each with its name in a comment. Asking for this familiar `idx # name` shape makes a valid answer much more likely.

### Step 3: Call the LLM

```python
response = call_llm(
    prompt, use_cache=(use_cache and self.cur_retry == 0)
)
```

This is the one simple call from [LLM Client Abstraction](04_llm_client_abstraction.md). Cache is used only on the first try, so if validation fails and PocketFlow retries, the retry gets a fresh answer instead of replaying the same mistake.

## Under the Hood Part 3: `exec()` — Strictly Check It Is a Perfect Permutation

LLMs are creative. They might forget an index, repeat one twice, or invent index `99`. If we trusted a bad order, a chapter would be missing, duplicated, or written about the wrong concept.

So this node checks like a strict teacher. Any problem raises `ValueError`, and PocketFlow retries automatically — remember `OrderChapters(max_retries=5, wait=20)` from [Tutorial Flow Orchestration](01_tutorial_flow_orchestration.md).

### Step 1: Extract and parse the YAML list

```python
yaml_str = response.strip().split("```yaml")[1].split("```")[0].strip()
ordered_indices_raw = yaml.safe_load(yaml_str)
if not isinstance(ordered_indices_raw, list):
    raise ValueError("LLM output is not a list")
```

The answer must be a list. A single number or a paragraph of text is not an ordering.

### Step 2: Parse each index and check it is in range

```python
if isinstance(entry, int):
    idx = entry
elif isinstance(entry, str) and "#" in entry:
    idx = int(entry.split("#")[0].strip())
else:
    idx = int(str(entry).strip())
if not (0 <= idx < num_abstractions):
    raise ValueError(f"Invalid index {idx}")
```

The LLM might answer `2`, `"2"`, or `"2 # Shared State"`. Taking the part before `#` handles all three. Then the number must point to a real abstraction — if there are 4 ideas, valid numbers are `0` to `3`.

### Step 3: Check there are no duplicates

```python
if idx in seen_indices:
    raise ValueError(f"Duplicate index {idx} found in ordered list.")
ordered_indices.append(idx)
seen_indices.add(idx)
```

Before the loop, `seen_indices` starts as an empty `set()`. Each accepted index is added to it. If the same index appears again, we stop immediately. Teaching the same chapter twice would leave no room for a missing one.

### Step 4: Check nothing is missing

```python
if len(ordered_indices) != num_abstractions:
    raise ValueError(
        f"Length does not match. Missing: {set(range(num_abstractions)) - seen_indices}"
    )
```

`set(range(num_abstractions))` is the full set of expected indices, like `{0, 1, 2, 3}`. Subtracting `seen_indices` shows exactly which ones are missing. The ordered list must be the same length as the abstractions list.

Together, the three checks guarantee a perfect permutation: **every abstraction appears exactly once, with no duplicates, no missing indices, and no out-of-range values.**

Finally, `exec()` returns the clean list of integers, and prints it so you can see it in the logs.

## Under the Hood Part 4: `post()` — Write the Notebook Page

```python
def post(self, shared, prep_res, exec_res):
    shared["chapter_order"] = exec_res
```

This is the same one-line handoff from [Shared State](02_shared_state.md). Only `post()` writes to the notebook, so a failed `exec()` never leaves a half-finished order behind.

## Where This Order Goes Next

This one page is followed by both remaining workers:

```mermaid
flowchart LR
    O["chapter_order"] --> W["WriteChapters"]
    W --> T["prev / next links + transitions"]
    O --> C["CombineTutorial"]
    C --> I["index.md in teaching order"]
```

- In [Chapter Writing](08_chapter_writing.md), the writer walks through `chapter_order` one index at a time. Position `i` becomes Chapter `i + 1`, and `chapter_order[i - 1]` tells it which chapter came just before. That is how it can write natural transitions like "In the previous chapter we saw..." and link to the previous and next chapters correctly.
- In [Tutorial Assembly and Output](09_tutorial_assembly_and_output.md), the same list builds the numbered table of contents in `index.md` and the filenames like `01_...md`, `02_...md`, in teaching order — not discovery order.

Without this step, chapters would be written and listed randomly, and "previous chapter" links would point to unrelated topics.

## Why This Design Is Nice

- **Foundational first, detailed later.** Beginners meet entry points and user-facing ideas before low-level helpers, like a foundation before a roof.
- **Numbers only, but strictly checked.** The output is a simple permutation of indices that later code can trust blindly, because duplicates, gaps, and invented indices were already rejected here.
- **Readable briefing for the LLM.** Translating relationships into `From X (Name) to Y (Name): Label` sentences gives the model both structure and meaning to reason with.
- **One order, used everywhere.** Writers, transitions, links, filenames, and the table of contents all follow the same `shared["chapter_order"]`, so they can never disagree.
- **Retry-safe.** A bad ordering fails loudly in this small node and triggers a fresh LLM attempt, instead of silently producing a broken tutorial downstream.

It is the tour-guide analogy again: first name the neighborhoods, then draw the roads, then let the guide decide the visiting order — and write that order down so everyone follows the same route.

## Summary

In this chapter you learned:

- **`OrderChapters`** is the curriculum planner: it turns a flat, discovery-ordered list of abstractions into a beginner-friendly teaching order.
- Its **`prep()`** lists each abstraction as `idx # name` and builds a context string from the project `summary` plus readable relationship sentences with names and labels.
- Its **`exec()`** prompts the LLM to order abstractions from most foundational or user-facing to most detailed or low-level, expecting a YAML list of `idx # name` entries.
- It **strictly validates a perfect permutation**: every index must be in range, appear exactly once with no duplicates, and none may be missing — otherwise it raises an error and PocketFlow retries.
- Its **`post()`** writes the list of indices to `shared["chapter_order"]`, which [Chapter Writing](08_chapter_writing.md) uses for natural transitions and previous-chapter links, and which the final assembly uses for a logical table of contents.

Now that we know *what* to teach and *in what order*, the next worker will actually write the chapters. Continue to [Chapter Writing](08_chapter_writing.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
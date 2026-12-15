# Chapter 6: Chapter Ordering

In [Relationship Analysis and Project Summary](05_relationship_analysis_and_project_summary_.md), we drew a map of Maya's shop: the **Shop Entry Point** uses the **Shopping Cart**, and the cart stores **Product Model** items. We also got a short summary of the whole project.

But a map still does not tell a beginner where to *start reading*.

That is the job of the fourth runner, `OrderChapters`. It is the **curriculum designer**.

> Think of it like arranging textbook chapters so you learn the alphabet before writing essays. Or planning a tour so you see the city gate first, then the market, then the tiny workshop in the back — not the other way around.

## Maya's Problem: Landmarks With No Reading Order

After the previous chapter, Maya's clipboard looks like this:

```python
shared["abstractions"] = [
    {"name": "Product Model", "files": [1]},
    {"name": "Shopping Cart", "files": [0, 2]},
    {"name": "Shop Entry Point", "files": [0]},
]
shared["relationships"]["summary"] = "**My Shop** is a tiny store..."
```

Notice the numbering. These are **abstraction indices**, not chapter numbers:

- `0` = Product Model
- `1` = Shopping Cart
- `2` = Shop Entry Point

If we taught them in that order, Maya's visitors would first meet a low-level product card, with no idea why it exists. That is confusing.

A better first lesson is the big picture: "Here is the shop door a customer walks through." Then: "Here is the basket they carry." Then: "Here is the recipe card for each product inside the basket."

`OrderChapters` must turn the list `[0, 1, 2]` into a teaching order like `[2, 1, 0]`. That tiny list of numbers will later decide chapter numbers, filenames, and previous/next links. It writes no chapter text itself — it only decides the table of contents.

## The Big Idea in Plain Words

1. `prep` packs the abstraction names, the project summary, and the relationship list into one context.
2. `exec` asks the LLM: "What is the best order to teach these, first to last?"
3. The LLM replies with a YAML list like `- 2 # Shop Entry Point`.
4. `exec` validates strictly: every index must appear **exactly once**, with no duplicates and no missing pieces.
5. `post` writes the result to `shared["chapter_order"]`.

It follows the same rhythm from [Flow Orchestration and Shared State](02_flow_orchestration_and_shared_state_.md): `prep` reads, `exec` works, `post` writes back.

```mermaid
sequenceDiagram
    participant S as shared
    participant OC as OrderChapters
    participant LLM as LLM
    S->>OC: prep reads abstractions + relationships
    OC->>LLM: prompt asks best teaching order
    LLM-->>OC: YAML list: 2, 1, 0
    OC->>OC: validate exactly once each
    OC->>S: post writes chapter_order
```

## Step 1: `prep` — Pack the Menu and the Map

`prep` reads only what this node needs:

```python
def prep(self, shared):
    abstractions = shared["abstractions"]
    relationships = shared["relationships"]
    project_name = shared["project_name"]
    language = shared.get("language", "english")
    use_cache = shared.get("use_cache", True)
```

First, it builds a short menu of abstractions, using the same numbered trick from [Core Abstraction Identification](04_core_abstraction_identification_.md):

```python
for i, a in enumerate(abstractions):
    abstraction_info_for_prompt.append(
        f"- {i} # {a['name']}"
    )
abstraction_listing = "\n".join(abstraction_info_for_prompt)
```

For Maya, that menu is:

```
- 0 # Product Model
- 1 # Shopping Cart
- 2 # Shop Entry Point
```

Next, it builds the context from the summary and the map from Chapter 5. It translates raw numbers back into names, so the LLM reads a story, not just digits:

```python
context = f"Project Summary:\n{relationships['summary']}\n\n"
context += "Relationships:\n"
for rel in relationships["details"]:
    from_name = abstractions[rel["from"]]["name"]
    to_name = abstractions[rel["to"]]["name"]
    context += f"- From {rel['from']} ({from_name}) to {rel['to']} ({to_name}): {rel['label']}\n"
```

Now the context says something like: "From 2 (Shop Entry Point) to 1 (Shopping Cart): Uses". That is exactly what a curriculum designer needs: who depends on whom.

`prep` returns the listing, the context, the count `len(abstractions)`, the project name, a small language note, and the cache flag. If Maya asked for Spanish, the names and summary might already be in Spanish, so a note like "(Names might be in Spanish)" is added. The ordering logic itself does not change.

## Step 2: `exec` — Ask for a Teaching Order

The prompt gives the LLM one clear instruction, simplified here:

```python
prompt = f"""
Best order to explain these abstractions, first to last?
First: foundational, user-facing, or entry points
Then: detailed, lower-level implementation details
Output format: `idx # AbstractionName`
"""
```

That rule — big picture first, supporting machinery later — is the heart of this chapter. Good ordering prevents confusion: beginners meet the whole shop before they meet its smallest parts.

For Maya, a good reply looks like this:

```yaml
- 2 # Shop Entry Point
- 1 # Shopping Cart
- 0 # Product Model
```

Read it as chapter numbers: abstraction `2` becomes Chapter 1, abstraction `1` becomes Chapter 2, abstraction `0` becomes Chapter 3. Abstraction indices and chapter numbers are *different things* being rearranged.

Then the node makes its AI call, with the same cache rule you have seen before — cache only on the first try, so a retry gets a fresh answer:

```python
response = call_llm(
    prompt,
    use_cache=(use_cache and self.cur_retry == 0)
)
```

`call_llm` is explained in [LLM Calling, Caching, and Provider Abstraction](09_llm_calling__caching__and_provider_abstraction_.md).

## Step 3: `exec` — Trust, But Verify Strictly

An LLM reply is a draft, not a fact. It might forget an abstraction, repeat one twice, or invent number `99`. A wrong order here would silently drop a chapter or teach the same idea twice, so this node checks very carefully.

First, the reply must be a list:

```python
ordered_indices_raw = yaml.safe_load(yaml_str)
if not isinstance(ordered_indices_raw, list):
    raise ValueError("LLM output is not a list")
ordered_indices = []
seen_indices = set()
```

Next, each entry is turned into a plain integer. The LLM may reply with `2` or with `"2 # Shop Entry Point"` — the code takes the part before `#` either way:

```python
for entry in ordered_indices_raw:
    if isinstance(entry, int):
        idx = entry
    elif isinstance(entry, str) and "#" in entry:
        idx = int(entry.split("#")[0].strip())
    else:
        idx = int(str(entry).strip())
```

Then come the two most important checks: the number must be real, and it must not have appeared before:

```python
if not (0 <= idx < num_abstractions):
    raise ValueError(f"Invalid index {idx}")
if idx in seen_indices:
    raise ValueError(f"Duplicate index {idx}")
ordered_indices.append(idx)
seen_indices.add(idx)
```

Finally, after the loop, every abstraction must be present. No missing chapters allowed:

```python
if len(ordered_indices) != num_abstractions:
    raise ValueError(
        f"Missing indices: {set(range(num_abstractions)) - seen_indices}"
    )
return ordered_indices
```

Here is that validation as a picture:

```mermaid
flowchart TD
    A["LLM returns list"] --> B{"Every index valid?"}
    B -->|no| X["Raise error, retry"]
    B -->|yes| C{"No duplicates?"}
    C -->|no| X
    C -->|yes| D{"All included?"}
    D -->|no| X
    D -->|yes| E["Save chapter_order"]
```

In a table, for Maya's three abstractions:

| LLM returns | Problem | Result |
|---|---|---|
| `[2, 1, 0]` | Perfect — each exactly once | Accept |
| `[2, 1]` | Missing `0` | Raise error, retry |
| `[2, 1, 1, 0]` | Duplicate `1` | Raise error, retry |
| `[2, 1, 99]` | Invalid index `99` | Raise error, retry |

Raising `ValueError` is useful, not scary: PocketFlow will retry this node instead of letting a broken table of contents poison every later chapter.

## Step 4: `post` — Write the Table of Contents

```python
def post(self, shared, prep_res, exec_res):
    shared["chapter_order"] = exec_res
```

Maya's clipboard now has its next box filled:

```python
shared["chapter_order"] = [2, 1, 0]
# Chapter 1: Shop Entry Point
# Chapter 2: Shopping Cart
# Chapter 3: Product Model
```

That one list has a surprisingly big downstream effect. In [Batch Chapter Writing](07_batch_chapter_writing_.md), the writer walks `chapter_order` in order:

```python
for i, abstraction_index in enumerate(chapter_order):
    chapter_num = i + 1
    filename = f"{i+1:02d}_{safe_name}.md"
```

So position `0` in the list becomes Chapter 1 and file `01_...md`, position `1` becomes Chapter 2, and so on. The same list also decides each chapter's previous and next links: Chapter 2's "previous" is whatever came before it in `chapter_order`, and its "next" is whatever comes after. The final assembly in [Tutorial Assembly and Output](08_tutorial_assembly_and_output_.md) uses it again to list chapters in the index page.

In short: `OrderChapters` writes no prose, but it decides the shape of the whole book.

## End-to-End: Maya's Run

1. `AnalyzeRelationships` filled `shared["relationships"]` with a summary and a who-uses-whom map.
2. `OrderChapters.prep` built the `- 0 # Product Model` menu and a context with the summary plus lines like "From 2 (Shop Entry Point) to 1 (Shopping Cart): Uses".
3. `exec` asked the LLM for the best teaching order, foundational and user-facing ideas first.
4. The LLM replied `[2, 1, 0]` in YAML. The node checked the list shape, that every index is real, that there are no duplicates, and that nothing is missing.
5. `post` wrote `[2, 1, 0]` to `shared["chapter_order"]`.

## Conclusion

You now understand the curriculum designer step:

- `OrderChapters` in `nodes.py` sequences abstractions from foundational, user-facing ideas toward deeper implementation details
- `prep` feeds the LLM the abstraction menu plus the summary and relationship context from Chapter 5
- `exec` asks for an ordered YAML list of `idx # Name` entries, then validates that every index appears exactly once — valid range, no duplicates, none missing
- `post` stores the result as `shared["chapter_order"]`, which directly determines chapter numbers, filenames, and previous/next links during writing

No chapters have been written yet. But now the landmarks have a reading order a beginner can actually follow.

Next, in [Batch Chapter Writing](07_batch_chapter_writing_.md), we will use this order to write one friendly chapter for each abstraction, in sequence.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
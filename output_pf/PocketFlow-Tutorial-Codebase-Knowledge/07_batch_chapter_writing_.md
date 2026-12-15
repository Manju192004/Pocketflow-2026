# Chapter 7: Batch Chapter Writing

In [Chapter Ordering](06_chapter_ordering_.md), we decided the reading order for Maya's shop: `[2, 1, 0]` — first the Shop Entry Point, then the Shopping Cart, then the Product Model.

But Maya still has no actual lessons to read. She has a table of contents with blank pages.

That is the job of the fifth runner, `WriteChapters`. It is the **teacher who writes the lessons, one by one, in order**.

> Think of a teacher writing a textbook in sequence. She does not write Chapter 3 before remembering what she explained in Chapter 1. She keeps her earlier lessons in mind, so Chapter 2 can say, "Remember the shop door from last time? Now here is the basket you carry inside."

## Maya's Problem: A Table of Contents With No Words

After the previous chapter, Maya's clipboard looks like this:

```python
shared["chapter_order"] = [2, 1, 0]
shared["abstractions"] = [
    {"name": "Product Model", "files": [1]},
    {"name": "Shopping Cart", "files": [0, 2]},
    {"name": "Shop Entry Point", "files": [0]},
]
```

Notice again: `0`, `1`, `2` are abstraction numbers from [Core Abstraction Identification](04_core_abstraction_identification_.md), not chapter numbers. `WriteChapters` must turn each abstraction into one finished Markdown chapter:

1. Chapter 1: Shop Entry Point
2. Chapter 2: Shopping Cart
3. Chapter 3: Product Model

Each chapter needs its own code snippets, a friendly explanation, links to other chapters, and a smooth transition from the chapter before it. Writing all three in one giant LLM call would be confusing and too long. So this node writes them **one at a time, in order**.

## The Big Idea in Plain Words

1. `prep` builds one packed "suitcase" per chapter: its code, its place in the full table of contents, and its previous/next neighbours.
2. PocketFlow's `BatchNode` then calls `exec` once per suitcase, in order.
3. Each `exec` call asks the LLM to write that one chapter, and shows it summaries of the chapters already written.
4. `exec` checks the heading is exactly right before keeping the chapter.
5. `post` writes the finished list to `shared["chapters"]`.

This follows the same rhythm from [Flow Orchestration and Shared State](02_flow_orchestration_and_shared_state_.md) — `prep` reads, `exec` works, `post` writes back — with one twist: `exec` runs many times.

```mermaid
sequenceDiagram
    participant S as shared
    participant WC as WriteChapters
    participant LLM as LLM
    S->>WC: prep builds one item per chapter
    WC->>LLM: chapter prompt + previous summaries
    LLM-->>WC: Markdown for this chapter
    WC->>S: post writes shared["chapters"]
```

A normal `Node` does one job once. A `BatchNode` does the *same* job repeatedly for a list of items. That is perfect here: "write a chapter" is the same job, just with a different topic each time.

| | Normal Node | `WriteChapters` (BatchNode) |
|---|---|---|
| `prep` returns | One bundle of inputs | A **list** of bundles, one per chapter |
| `exec` runs | Once | **Once per item, in order** |
| `post` receives | One result | A **list** of results, in the same order |

## Step 1: `prep` — Pack One Suitcase Per Chapter

`prep` reads only what it needs from the clipboard, and prepares a temporary notebook for remembering finished chapters:

```python
chapter_order = shared["chapter_order"]
abstractions = shared["abstractions"]
files_data = shared["files"]
self.chapters_written_so_far = []
```

That last line is the teacher's notebook. It is not in `shared` yet. It lives on the node itself so each `exec` call can add to it, and the next call can read it. `post` will clean it up later.

### Build the full table of contents first

Before writing anything, `prep` walks `chapter_order` and invents a safe filename for every chapter:

```python
for i, abstraction_index in enumerate(chapter_order):
    chapter_num = i + 1
    chapter_name = abstractions[abstraction_index]["name"]
    safe_name = "".join(c if c.isalnum() else "_" for c in chapter_name).lower()
    filename = f"{i+1:02d}_{safe_name}.md"
```

In plain English: position `0` in the order becomes Chapter 1, position `1` becomes Chapter 2, and so on. Spaces become underscores, so "Shop Entry Point" becomes `01_shop_entry_point.md`. That numbering trick is why Chapter 6 mattered so much.

It also stores a mapping from abstraction index to chapter info, and builds one complete listing string:

```python
all_chapters.append(f"{chapter_num}. [{chapter_name}]({filename})")
chapter_filenames[abstraction_index] = {"num": chapter_num, "name": chapter_name, "filename": filename}
full_chapter_listing = "\n".join(all_chapters)
```

For Maya, that listing is:

```
1. [Shop Entry Point](01_shop_entry_point.md)
2. [Shopping Cart](02_shopping_cart.md)
3. [Product Model](03_product_model.md)
```

Every chapter prompt will receive this full listing. That way, when the Shopping Cart chapter needs to link to the Product Model, the LLM already knows the correct filename — no guessing.

### Find each chapter's neighbours

Smooth transitions need previous and next info:

```python
prev_chapter = None
if i > 0:
    prev_chapter = chapter_filenames[chapter_order[i - 1]]
next_chapter = None
if i < len(chapter_order) - 1:
    next_chapter = chapter_filenames[chapter_order[i + 1]]
```

Chapter 1 has no previous chapter, so `prev_chapter` stays `None`. The last chapter has no next chapter. Every chapter in the middle gets both neighbours, looked up from the mapping built above.

### Attach only the relevant code

Each abstraction already knows which files belong to it, from Chapter 4. `prep` reuses the helper from [Relationship Analysis and Project Summary](05_relationship_analysis_and_project_summary_.md) to fetch just those files:

```python
related_files_content_map = get_content_for_indices(
    files_data, abstraction_details.get("files", [])
)
# Shopping Cart -> files [0, 2] -> {"0 # main.py": "...", "2 # cart.py": "..."}
```

The Shopping Cart chapter will see `main.py` and `cart.py` — not the whole project. That keeps each prompt focused and beginner-friendly.

### Assemble the list of suitcases

Finally, `prep` packs everything for one chapter into a dictionary and adds it to the list:

```python
items_to_process.append({
    "chapter_num": i + 1,
    "abstraction_details": abstraction_details,
    "related_files_content_map": related_files_content_map,
    "full_chapter_listing": full_chapter_listing,
    "prev_chapter": prev_chapter, "next_chapter": next_chapter,
    # + project_name, language, use_cache, chapter_filenames ...
})
```

If an index in `chapter_order` were invalid, it prints a warning and skips that item instead of crashing. Then `prep` returns `items_to_process`. PocketFlow now knows: "Call `exec` once for each item in this list, in order."

## Step 2: `exec` — Write One Lesson, Remembering the Last Ones

`exec` receives a single suitcase — one chapter's worth of inputs. First it unpacks the name and description, and formats the code snippets into readable text:

```python
file_context_str = "\n\n".join(
    f"--- File: {idx_path.split('# ')[1] if '# ' in idx_path else idx_path} ---\n{content}"
    for idx_path, content in item["related_files_content_map"].items()
)
```

That turns the helper's map back into labelled sections like `--- File: shop/cart.py ---` followed by the code. The LLM can now quote real code from Maya's project.

Next comes the teacher's memory. This is the heart of the chapter:

```python
previous_chapters_summary = "\n---\n".join(self.chapters_written_so_far)
# First chapter: the list is empty, so the prompt says "This is the first chapter."
```

After Chapter 1 is written, its full Markdown is stored in `self.chapters_written_so_far`. When Chapter 2 is written, that text is included in its prompt. When Chapter 3 is written, Chapters 1 and 2 are both included. The teacher never forgets what students already learned — that is how transitions stay smooth.

If Maya asked for `--language spanish`, a short instruction is added telling the LLM to write the *entire* chapter in Spanish, including explanations and code comments, since some inputs may already be translated:

```python
if language.lower() != "english":
    lang_cap = language.capitalize()
    language_instruction = f"IMPORTANT: Write the ENTIRE chapter in {lang_cap}..."
```

### The prompt: strict instructions for a friendly lesson

The prompt itself is a template. Simplified, it looks like this:

```python
prompt = f"""
Write Chapter {chapter_num} about "{abstraction_name}".
Description: {abstraction_description}
Structure: {item["full_chapter_listing"]}
Previous: {previous_chapters_summary or "This is the first chapter."}
Code: {file_context_str}
# ... strict instructions below ...
"""
```

Notice what is packed in: the concept name and its beginner-friendly description from Chapter 4, the full table of contents, the previous chapters, and only this chapter's code. The LLM is never asked to write the whole tutorial at once.

Then come the strict instructions. In plain English, every chapter must:

- Start with `# Chapter {num}: {name}` and, if not first, open with a transition linking to the previous chapter
- Start with a concrete use case and explain what problem this idea solves, very minimally
- Break complex ideas into smaller concepts, one by one
- Keep **every code block under 10 lines**, simplify aggressively, use comments to skip unimportant details, and explain right after each block
- First walk through what happens step-by-step with a simple `sequenceDiagram` (at most 5 participants), then dive into code
- Use analogies and examples heavily throughout
- Link to other chapters with proper Markdown links, using the full listing to find correct filenames
- Use Mermaid diagrams for complex concepts
- End with a conclusion and a link to the next chapter
- Sound welcoming, and output *only* the Markdown for this chapter

Those rules are why the finished tutorial feels consistent from chapter to chapter, even though each chapter is a separate LLM call.

Then the node makes its call, with the same cache rule you have seen before — cache only on the first try, so a retry gets a fresh answer. `call_llm` itself is explained in [LLM Calling, Caching, and Provider Abstraction](09_llm_calling__caching__and_provider_abstraction_.md):

```python
chapter_content = call_llm(
    prompt, use_cache=(use_cache and self.cur_retry == 0)
)
self.chapters_written_so_far.append(chapter_content)
return chapter_content
```

That middle line is small but crucial: the new chapter is added to the teacher's notebook *before* returning, so the next `exec` call will include it as context.

## Step 3: `exec` — Enforce the Correct Heading

An LLM might forget the heading, or write `# Shopping Cart` instead of `# Chapter 2: Shopping Cart`. The node does not trust it — it fixes it:

```python
actual_heading = f"# Chapter {chapter_num}: {abstraction_name}"
if not chapter_content.strip().startswith(f"# Chapter {chapter_num}"):
    lines = chapter_content.strip().split("\n")
    if lines and lines[0].startswith("#"):
        lines[0] = actual_heading
        chapter_content = "\n".join(lines)
    else:
        chapter_content = f"{actual_heading}\n\n{chapter_content}"
```

In plain English: if the chapter does not already start with the right heading, replace its first heading line if it has one, otherwise prepend the correct heading. Later steps rely on this exact format, so enforcing it here saves trouble downstream.

## Step 4: `post` — Hand the Finished Lessons Back

After `exec` has run for every item, PocketFlow calls `post` once with the full list of results:

```python
def post(self, shared, prep_res, exec_res_list):
    shared["chapters"] = exec_res_list
    del self.chapters_written_so_far
```

`exec_res_list` is a list of Markdown strings, in chapter order — Chapter 1 first, Chapter 2 second, and so on. `post` writes that list to `shared["chapters"]` and deletes the temporary notebook, since its job is done. The clipboard now carries finished prose, not just a plan.

## End-to-End: Maya's Run

1. `OrderChapters` filled `shared["chapter_order"]` with `[2, 1, 0]`.
2. `WriteChapters.prep` built filenames like `01_shop_entry_point.md`, the full 3-line table of contents, and prev/next info for each chapter. It attached only each abstraction's own files as code snippets.
3. PocketFlow called `exec` for Chapter 1. With an empty notebook, the prompt said "This is the first chapter." The LLM wrote the Shop Entry Point lesson following all the strict rules.
4. `exec` fixed the heading if needed, stored Chapter 1 in the notebook, and returned it.
5. `exec` ran again for Chapter 2, now including Chapter 1 as context so it could open with a transition like "In [Shop Entry Point](01_shop_entry_point.md) we walked through the door..." Then again for Chapter 3, with both earlier chapters in context.
6. `post` wrote all three Markdown strings, in order, to `shared["chapters"]` and cleaned up the notebook.

## Conclusion

You now understand the teacher step:

- `WriteChapters` in `nodes.py` is a PocketFlow `BatchNode`: `prep` returns one item per chapter, `exec` runs once per item in order, and `post` receives the full list
- `prep` builds the full table of contents with safe filenames, finds each chapter's previous and next neighbours, and attaches only that abstraction's relevant code via `get_content_for_indices`
- `exec` prompts the LLM chapter-by-chapter, feeding it the concept description, the full structure, its code snippets, and summaries of chapters already written in `self.chapters_written_so_far`
- Strict prompt instructions demand a concrete use case, code blocks under ten lines with explanations, analogies, a simple sequence diagram, cross-links to other chapters, and a concluding transition to the next chapter
- `exec` enforces the exact `# Chapter {num}: {name}` heading before keeping the result, and `post` stores the ordered list as `shared["chapters"]`

No files have been saved to disk yet — the chapters exist only as strings on the clipboard. That final saving step is next.

Next, in [Tutorial Assembly and Output](08_tutorial_assembly_and_output_.md), we will see how those strings become `index.md` and chapter files in Maya's output folder.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
# Chapter 8: Chapter Writing

Welcome back! In [Chapter Ordering](07_chapter_ordering.md), we decided the best order to teach the ideas in. Now we have a plan — but a plan is not yet a tutorial. Nobody has actually *written* anything for the reader to read.

If you need a refresher on where this worker sits, revisit [Tutorial Flow Orchestration](01_tutorial_flow_orchestration.md). `WriteChapters` is the fifth worker, right after `OrderChapters` and before [Tutorial Assembly and Output](09_tutorial_assembly_and_output.md).

## The Problem: A Plan Is Not a Book

Here is our central use case again:

```bash
python main.py --repo https://github.com/example/demo
```

After the previous steps, we know:

- the important ideas from [Core Abstraction Identification](05_core_abstraction_identification.md)
- how they connect from [Relationship Analysis](06_relationship_analysis.md)
- the teaching order from [Chapter Ordering](07_chapter_ordering.md)

But we still need actual prose: one friendly chapter per idea, in the right order, with transitions like "Welcome back! In the previous chapter we saw...", links to other chapters, short code examples, and diagrams.

Think of an **author writing a book chapter by chapter**. Chapter 2 must remember what Chapter 1 already explained, so it does not repeat everything, and it can say "remember the notebook from last time?" A good author also knows the whole table of contents in advance, so cross-references point to the right places.

`WriteChapters` is that author. It is special because it is a **BatchNode**: instead of doing its job once, it repeats the same job — "write one chapter" — once for each item in a list.

## The Big Picture

```mermaid
flowchart LR
    A["shared order + abstractions + files"] --> B["prep: TOC, filenames, trays"]
    B --> C["exec per chapter: prompt + call_llm"]
    C --> D["fix heading, remember chapter"]
    D --> E["post: shared chapters"]
```

In plain English: `prep()` prepares one tray per chapter, `exec()` writes each chapter and remembers it for the next one, and `post()` finally writes all finished chapters into the shared notebook from [Shared State](02_shared_state.md).

This is the one difference from earlier workers:

| | Normal `Node` | `BatchNode` (`WriteChapters`) |
|---|---|---|
| `prep()` returns | one tray | a list of trays, one per chapter |
| `exec()` runs | once | once per tray |
| `post()` receives | one result | a list of results, in order |

## A Dummy Example, Start to Finish

```mermaid
sequenceDiagram
    participant F as Flow
    participant W as WriteChapters
    participant L as call_llm
    participant S as shared
    F->>W: prep returns one tray per chapter
    W->>L: prompt Ch.1, then Ch.2 with Ch.1 summary
    L-->>W: Markdown chapters, accumulated in order
    W->>S: post writes shared["chapters"]
```

Step by step:

1. The Flow passes `shared` to `WriteChapters`.
2. `prep()` builds the full table of contents and one tray per chapter.
3. `exec()` is called for Chapter 1, then Chapter 2, then Chapter 3, and so on.
4. Each `exec()` call sends a prompt to `call_llm`, gets Markdown back, fixes the heading if needed, and remembers the finished chapter.
5. `post()` saves the whole list as `shared["chapters"]` for [Tutorial Assembly and Output](09_tutorial_assembly_and_output.md).

Fun fact: the chapter you are reading right now is exactly the kind of Markdown this worker produces.

## What Goes In, What Comes Out

Before this worker runs, the notebook already has the order, the ideas, and the files:

```python
shared = {
    "chapter_order": [1, 0, 2],
    "abstractions": [{"name": "Tutorial Flow", "files": [0, 1], ...}, ...],
    "files": [("main.py", "..."), ("nodes.py", "...")],
    "project_name": "demo",
    "language": "english",
    "use_cache": True,
}
```

`chapter_order`, `abstractions`, and `files` are required. `language` and `use_cache` have safe defaults, just like in earlier chapters.

After a successful run, one new page appears:

```python
shared["chapters"] = [
    "# Chapter 1: Tutorial Flow\n\nWelcome! ...",
    "# Chapter 2: Shared State\n\nWelcome back! ...",
]
print(len(shared["chapters"]))  # e.g. 3
```

This is the output: a list of Markdown strings, in teaching order. Position `0` is Chapter 1, position `1` is Chapter 2, and so on. The next worker will save each string to its own `.md` file.

## Under the Hood Part 1: `prep()` — Prepare Every Chapter Tray

### Step 1: Read what you need, and start with an empty memory

```python
chapter_order = shared["chapter_order"]
abstractions = shared["abstractions"]
files_data = shared["files"]
project_name = shared["project_name"]
language = shared.get("language", "english")
use_cache = shared.get("use_cache", True)
self.chapters_written_so_far = []
```

That last line is the author's desk notebook. It starts empty, lives only during this node's run (not in `shared` yet), and will collect finished chapters as `exec()` runs again and again.

### Step 2: Build the full table of contents and safe filenames

```python
for i, abstraction_index in enumerate(chapter_order):
    chapter_name = abstractions[abstraction_index]["name"]
    safe_name = "".join(c if c.isalnum() else "_" for c in chapter_name).lower()
    filename = f"{i + 1:02d}_{safe_name}.md"
    all_chapters.append(f"{i + 1}. [{chapter_name}]({filename})")
```

In plain English: walk the teaching order, look up each abstraction's name, and turn it into a safe filename. Every character that is not a letter or number becomes `_`, everything is lowercased, and the chapter number is padded to two digits:

- `Chapter Writing` becomes `chapter_writing`
- Chapter 8 becomes `08_chapter_writing.md`

It also builds a lookup map so later code can find a chapter's number, name, and filename from its abstraction index:

```python
chapter_filenames[abstraction_index] = {
    "num": chapter_num, "name": chapter_name, "filename": filename,
}
```

Joining `all_chapters` gives the `full_chapter_listing` — the same numbered table of contents you saw at the top of this tutorial. Every chapter prompt will include it, so the LLM can create correct links like `[Shared State](02_shared_state.md)` instead of guessing filenames.

### Step 3: For each chapter, gather its details, code, and neighbors

```python
related_map = get_content_for_indices(files_data, abstraction_details.get("files", []))
prev_chapter = chapter_filenames[chapter_order[i - 1]] if i > 0 else None
next_chapter = chapter_filenames[chapter_order[i + 1]] if i < len(chapter_order) - 1 else None
```

Three friendly ideas here:

1. **Only relevant code.** `get_content_for_indices` (the helper from [Relationship Analysis](06_relationship_analysis.md)) fetches just the files listed for this abstraction, such as `nodes.py` for this chapter — not the whole repo.
2. **Previous chapter.** Based on position `i` in the teaching order, not the discovery index. Chapter 1 has no previous chapter.
3. **Next chapter.** Same idea in the other direction. The last chapter has no next chapter.

Each tray put on the list looks like this (simplified):

```python
items_to_process.append({
    "chapter_num": i + 1,
    "abstraction_details": abstraction_details,
    "related_files_content_map": related_map,
    "full_chapter_listing": full_chapter_listing,
    "prev_chapter": prev_chapter, "next_chapter": next_chapter,
    "language": language, "use_cache": use_cache,
})
```

The real tray also carries `abstraction_index`, `project_name`, and the `chapter_filenames` map. If an index in `chapter_order` were invalid, `prep()` prints a warning and skips it. Finally, `prep()` returns `items_to_process` — and because this is a BatchNode, PocketFlow will call `exec()` once per tray.

## Under the Hood Part 2: `exec()` — Write One Chapter, Remember It

### Step 1: Format this chapter's code and recall previous chapters

```python
file_context_str = "\n\n".join(
    f"--- File: {idx_path} ---\n{content}"
    for idx_path, content in item["related_files_content_map"].items()
)
previous_chapters_summary = "\n---\n".join(self.chapters_written_so_far)
```

For Chapter 1, `previous_chapters_summary` is empty, so the prompt says "This is the first chapter." For Chapter 3, it contains Chapters 1 and 2 joined by `---`. That is how the author "remembers what came before" and can write a natural opening transition without repeating earlier explanations.

### Step 2: Add a language instruction if needed

```python
if language.lower() != "english":
    language_instruction = f"IMPORTANT: Write this ENTIRE chapter in **{language.capitalize()}**..."
```

If you asked for a tutorial in Spanish, the *entire* chapter — explanations, examples, and ideally code comments — must come back in Spanish, except for code syntax and proper nouns. The prompt also adds small notes explaining which inputs might already be translated.

### Step 3: Build the prompt — the author's instructions

```python
prompt = f"""
Write a chapter about "{abstraction_name}" (Chapter {chapter_num}).
Concept: {abstraction_description}
Structure: {item["full_chapter_listing"]}
Previous chapters: {previous_chapters_summary or "This is the first chapter."}
Code: {file_context_str}
# ... instructions: short code, analogies, diagram, links ...
"""
```

The real prompt then gives the LLM a strict style guide. Notice: this is the very style guide that produced Chapters 1 to 7, and this chapter. In short, each chapter must:

- Start with `# Chapter N: Name`, and open with a transition from the previous chapter, linked properly, if there is one.
- Start from a central use case, explain the problem it solves, and guide the beginner to solve it.
- Break complex ideas into small pieces, heavily using analogies and examples.
- Keep **every code block below 10 lines**, simplify aggressively, use comments to skip boring details, and explain right after each block.
- First walk through what happens step-by-step with a small Mermaid `sequenceDiagram` (at most 5 participants), then dive into simplified code.
- Always link to other chapters using the table of contents, like `[Chapter Title](filename.md)`, never guessing a filename.
- End with a summary and a linked transition to the next chapter, in a welcoming tone.
- Output *only* the Markdown for this chapter.

### Step 4: Call the LLM

```python
chapter_content = call_llm(prompt, use_cache=(use_cache and self.cur_retry == 0))
```

This is the one simple call from [LLM Client Abstraction](04_llm_client_abstraction.md). Cache is used only on the first try, so if PocketFlow retries this chapter, the retry gets a fresh answer instead of replaying the same cached mistake.

### Step 5: Fix the heading if the LLM forgot it

LLMs are creative, so this node double-checks the first line:

```python
actual_heading = f"# Chapter {chapter_num}: {abstraction_name}"
if not chapter_content.strip().startswith(f"# Chapter {chapter_num}"):
    lines = chapter_content.strip().split("\n")
    if lines and lines[0].strip().startswith("#"):
        lines[0] = actual_heading
    else:
        chapter_content = f"{actual_heading}\n\n{chapter_content}"
```

If the chapter starts with the wrong heading, it is replaced. If there is no heading at all, the correct one is prepended. Either way, the finished chapter is guaranteed to start correctly.

### Step 6: Remember this chapter, then return it

```python
self.chapters_written_so_far.append(chapter_content)
return chapter_content
```

Appending to the author's desk notebook is the key trick. The *next* call to `exec()` will include this chapter in `previous_chapters_summary`. Returning the string lets PocketFlow collect all chapter strings, in order, into one list.

## Under the Hood Part 3: `post()` — Write the Notebook Page

```python
def post(self, shared, prep_res, exec_res_list):
    shared["chapters"] = exec_res_list
    del self.chapters_written_so_far
    print(f"Finished writing {len(exec_res_list)} chapters.")
```

Notice `exec_res_list` (a list) instead of `exec_res` (a single result) — that is the BatchNode signature. Only `post()` writes to `shared`, and only after every chapter has been written, so a failed chapter does not leave a half-finished list behind. The temporary desk notebook is then cleaned up with `del`.

## Why This Design Is Nice

- **One author, successive chapters.** Accumulating `chapters_written_so_far` gives consistent terminology, smooth transitions, and no repeated explanations — like a real book.
- **Links are computed once, correctly.** Filenames, the table of contents, and previous/next information are all built in `prep()` from `chapter_order`, so every chapter links to the same correct filenames.
- **Only relevant code per chapter.** Fetching snippets with `get_content_for_indices` keeps each prompt focused and affordable, instead of pasting the whole repo into every chapter.
- **Consistent beginner-friendly style.** The strict prompt instructions — short code, analogies, a small sequence diagram, cross-links — make every chapter feel like part of the same tutorial.
- **Order is guaranteed.** BatchNode collects `exec()` results in tray order, which follows `chapter_order` from [Chapter Ordering](07_chapter_ordering.md).
- **Small safety nets.** Missing headings are fixed, invalid indices are skipped with a warning, retries bypass the cache, and the temporary memory is cleaned up afterwards.

It is the author analogy again: plan the whole book first, then write one chapter at a time, remembering everything already written, and only hand over the finished manuscript when all chapters are done.

## Summary

In this chapter you learned:

- **`WriteChapters`** is a `BatchNode` author: it writes one beginner-friendly Markdown chapter per abstraction, in teaching order.
- Its **`prep()`** builds the full table of contents, safe filenames like `08_chapter_writing.md`, a filename lookup map, and one tray per chapter containing the abstraction details, relevant code via `get_content_for_indices`, and previous/next chapter information.
- Its **`exec()`** runs once per chapter, prompting the LLM with the concept details, the full structure, a summary of chapters written so far, and code snippets — demanding short code blocks, analogies, Mermaid sequence diagrams, and cross-links, in the chosen language.
- It **fixes missing or wrong headings**, appends each finished chapter to `self.chapters_written_so_far` for the next chapter's context, and returns the Markdown string.
- Its **`post()`** receives all chapter strings in order as `exec_res_list`, writes them to `shared["chapters"]`, and deletes the temporary memory.

Now that every chapter exists as a Markdown string, the final worker will save them to disk and build the tutorial index. Continue to [Tutorial Assembly and Output](09_tutorial_assembly_and_output.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
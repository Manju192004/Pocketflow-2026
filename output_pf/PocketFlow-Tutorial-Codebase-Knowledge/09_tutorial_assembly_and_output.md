# Chapter 9: Tutorial Assembly and Output

Welcome back! In [Chapter Writing](08_chapter_writing.md), the author finished writing every chapter as a Markdown string in memory. But strings in memory are like loose pages scattered on a desk — useful, but not yet a book you can open, share, or read in order.

If you need a refresher on where this worker sits, revisit [Tutorial Flow Orchestration](01_tutorial_flow_orchestration.md). `CombineTutorial` is the sixth and final worker, right after `WriteChapters`.

## The Problem: Loose Pages Are Not a Book

Here is our central use case again:

```bash
python main.py --repo https://github.com/example/demo
```

After the previous steps, we know the important ideas, how they connect, the teaching order, and we have finished chapter text. But if the program ended right now, you would see nothing on disk. No files, no folder, nothing to read.

Think of a **publisher** or **bookbinder**. An author hands over loose chapters. The publisher binds them into a finished book, adds a cover, adds a contents page, and puts a map or diagram near the front so readers can see how everything fits together.

`CombineTutorial` is that publisher. It:

1. Builds a Mermaid diagram from the ideas and their relationships
2. Assembles an `index.md` cover and contents page
3. Adds a small attribution footer to every chapter
4. Creates `output/<project_name>/` and writes all files there
5. Records where the finished book lives, so the Flow can end cleanly

## The Big Picture

```mermaid
flowchart LR
    A["shared chapters + order + map"] --> B["prep: diagram + index text"]
    B --> C["exec: write files to disk"]
    C --> D["post: final_output_dir"]
```

In plain English: `prep()` builds all the text in memory first, `exec()` writes that text to real files, and `post()` writes one final page into the shared notebook from [Shared State](02_shared_state.md).

## A Dummy Example, Start to Finish

```mermaid
sequenceDiagram
    participant F as Flow
    participant CT as CombineTutorial
    participant S as shared
    participant FS as FileSystem
    F->>CT: prep(shared)
    CT->>FS: exec writes .md files
    CT->>S: post writes final_output_dir
```

Step by step:

1. The Flow passes `shared` to `CombineTutorial` — this is the last handoff in the whole pipeline.
2. `prep()` builds the Mermaid diagram, the full `index.md` text, and a list of chapter files with footers added.
3. `exec()` creates the output folder and writes `index.md` plus files like `01_<concept>.md`.
4. `post()` saves the output path as `shared["final_output_dir"]`.
5. The Flow ends, and you open the folder to read your tutorial.

## What Goes In, What Comes Out

Before this worker runs, the notebook already has every finished piece:

```python
shared = {
    "project_name": "demo",
    "output_dir": "output",
    "repo_url": "https://github.com/example/demo",
    "relationships": {"summary": "...", "details": [...]},
    "chapter_order": [1, 0, 2],
    "abstractions": [{"name": "Tutorial Flow", ...}, ...],
    "chapters": ["# Chapter 1: ...", ...],
}
```

Each key has a simple job. `relationships` comes from [Relationship Analysis](06_relationship_analysis.md) and holds the project `summary` plus the `details` connections. `chapter_order` comes from [Chapter Ordering](07_chapter_ordering.md) and gives the teaching order. `abstractions` comes from [Core Abstraction Identification](05_core_abstraction_identification.md) and gives the names. `chapters` is the list of finished Markdown strings from the previous chapter.

After a successful run, the notebook gains its final page:

```python
print(shared["final_output_dir"])
# output/demo
```

And on disk, you now have a real folder you can open:

```text
output/demo/
├── index.md
├── 01_tutorial_flow_orchestration.md
├── 02_shared_state.md
└── 09_tutorial_assembly_and_output.md
```

`index.md` is the front door: cover title, summary, source link, diagram, and contents page. Each numbered file is one bound chapter.

## Under the Hood Part 1: `prep()` — Build Everything in Memory First

Unlike the LLM-powered workers, this node never calls an LLM. There is no `call_llm` from [LLM Client Abstraction](04_llm_client_abstraction.md) here, because binding a book is deterministic string work — no AI guessing needed. `prep()` only assembles text and packs a tray for `exec()`.

### Step 1: Read settings and decide the destination folder

```python
project_name = shared["project_name"]
output_base_dir = shared.get("output_dir", "output")
output_path = os.path.join(output_base_dir, project_name)
repo_url = shared.get("repo_url")
```

`os.path.join("output", "demo")` becomes `output/demo`. If you passed a different `--output` folder on the command line, that base folder is used instead. `repo_url` is kept for the source link on the cover page, and it is simply `None` if you generated the tutorial from a local folder.

### Step 2: Read the four finished pieces

```python
relationships_data = shared["relationships"]
chapter_order = shared["chapter_order"]
abstractions = shared["abstractions"]
chapters_content = shared["chapters"]
```

These are required pages, written by earlier workers. If any were missing, this final step should fail loudly rather than publish a half-empty book.

### Step 3: Build the Mermaid diagram nodes

```python
mermaid_lines = ["flowchart TD"]
for i, abstr in enumerate(abstractions):
    node_id = f"A{i}"
    sanitized_name = abstr["name"].replace('"', "")
    mermaid_lines.append(f'    {node_id}["{sanitized_name}"]')
```

`flowchart TD` means a top-down Mermaid diagram. Each abstraction becomes one node with a short ID: `A0`, `A1`, `A2`, and so on, with its real name as the label, like `A0["Tutorial Flow"]`.

Notice the **sanitizing**: any double-quote character `"` is removed from the name. The label itself is wrapped in quotes for Mermaid, so a quote inside the name would break the diagram. Removing it is the simplest safe fix. This is different from filename sanitizing later — same idea, different job.

### Step 4: Add arrows and tame the labels

```python
from_node_id = f"A{rel['from']}"
to_node_id = f"A{rel['to']}"
edge_label = rel["label"].replace('"', "").replace("\n", " ")
if len(edge_label) > 30:
    edge_label = edge_label[:27] + "..."
mermaid_lines.append(f'    {from_node_id} -- "{edge_label}" --> {to_node_id}')
```

Each relationship detail from [Relationship Analysis](06_relationship_analysis.md) becomes one labeled arrow, such as `A0 -- "Manages" --> A1`. The label is sanitized the same way, and newlines are replaced with spaces so one label never breaks across diagram lines.

Then comes **truncating**: if a label is longer than 30 characters, it is cut to 27 characters plus `...`. A long sentence on an arrow would make the diagram unreadable, so short labels like "Uses" or "Manages" stay short by force.

### Step 5: Assemble `index.md` — cover, summary, source, and diagram

```python
index_content = f"# Tutorial: {project_name}\n\n"
index_content += f"{relationships_data['summary']}\n\n"
index_content += f"**Source Repository:** [{repo_url}]({repo_url})\n\n"
index_content += "```mermaid\n" + mermaid_diagram + "\n```\n\n"
index_content += "## Chapters\n\n"
```

This builds the cover page top to bottom: the tutorial title, the beginner-friendly project summary, a link back to the source repository, and the Mermaid diagram wrapped in a Mermaid code block so it renders as a picture. The summary, names, and labels might already be translated from earlier steps, while fixed headings like `## Chapters` stay in English.

### Step 6: Add numbered chapter links in teaching order

```python
for i, abstraction_index in enumerate(chapter_order):
    abstraction_name = abstractions[abstraction_index]["name"]
    safe_name = "".join(c if c.isalnum() else "_" for c in abstraction_name).lower()
    filename = f"{i+1:02d}_{safe_name}.md"
    index_content += f"{i+1}. [{abstraction_name}]({filename})\n"
```

This loop walks `chapter_order`, not the original discovery list, so the contents page follows the teaching order from [Chapter Ordering](07_chapter_ordering.md). The `safe_name` logic is the same one used in [Chapter Writing](08_chapter_writing.md): non-letter, non-number characters become `_`, everything is lowercased, and `f"{i+1:02d}"` pads Chapter 1 to `01`, Chapter 2 to `02`, and so on. Because the logic matches exactly, the filename in this contents link is the same filename that will be written to disk — and the same filename linked inside the chapters themselves.

### Step 7: Add the attribution footer and pack the tray

```python
chapter_content = chapters_content[i]
if not chapter_content.endswith("\n\n"):
    chapter_content += "\n\n"
chapter_content += "---\n\nGenerated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)"
chapter_files.append({"filename": filename, "content": chapter_content})
```

Each chapter gets a `---` separator and a "Generated by" footer giving credit and provenance. The same footer is also added to `index.md` after the loop. If an index in `chapter_order` did not match the abstractions or chapter text, `prep()` prints a warning and skips that entry instead of crashing the whole book.

Finally, everything is packed onto one tray:

```python
return {
    "output_path": output_path,
    "index_content": index_content,
    "chapter_files": chapter_files,
}
```

`exec()` will receive only this tray — a destination, one cover text, and a list of filename-and-content pairs.

## Under the Hood Part 2: `exec()` — Create the Folder and Write Files

Now the real disk work happens. This part is deliberately boring: no LLM, no decisions, just writing strings to files.

### Step 1: Create the output folder and write `index.md`

```python
os.makedirs(output_path, exist_ok=True)
index_filepath = os.path.join(output_path, "index.md")
with open(index_filepath, "w", encoding="utf-8") as f:
    f.write(index_content)
```

`os.makedirs(..., exist_ok=True)` creates `output/demo/` if needed, and politely does nothing if a rerun already created it. The `with open(...)` block writes the cover text to `index.md` in UTF-8, so translated tutorials save correctly too.

### Step 2: Write each chapter file

```python
for chapter_info in chapter_files:
    chapter_filepath = os.path.join(output_path, chapter_info["filename"])
    with open(chapter_filepath, "w", encoding="utf-8") as f:
        f.write(chapter_info["content"])
return output_path
```

The loop takes each `{"filename": ..., "content": ...}` pair from the tray and writes it as its own `.md` file, like `01_tutorial_flow_orchestration.md`. Returning `output_path` hands the finished location to `post()`.

## Under the Hood Part 3: `post()` — Write the Final Notebook Page

```python
def post(self, shared, prep_res, exec_res):
    shared["final_output_dir"] = exec_res
    print(f"\nTutorial generation complete! Files are in: {exec_res}")
```

This is the same one-line handoff from [Shared State](02_shared_state.md), and it is the last page ever written. Only `post()` writes to `shared`, so the notebook now tells `main.py` — and you — exactly where the finished tutorial lives.

## Why This Design Is Nice

- **Publisher separate from author.** [Chapter Writing](08_chapter_writing.md) worries about prose and transitions; this node only worries about binding, covering, and saving. Each worker keeps one job.
- **No LLM in the final step.** Building a diagram and writing files is deterministic, fast, and free — unlike the middle steps, this node needs no retries, which is why it is created without retry settings in [Tutorial Flow Orchestration](01_tutorial_flow_orchestration.md).
- **One order, used everywhere.** The contents page, the filenames, and the links inside chapters all follow `chapter_order` and the same `safe_name` logic, so they can never disagree.
- **The diagram is protected.** Sanitizing quotes and newlines, plus truncating labels to 30 characters, keeps the Mermaid picture readable instead of broken or stretched.
- **`index.md` is a friendly front door.** Title, summary, source link, diagram, and numbered contents give a beginner every orientation tool on one page.
- **Safe to rerun.** `exist_ok=True` allows rerunning into the same folder, files are overwritten cleanly, and a mismatched entry is skipped with a warning rather than losing the whole book.

It is the bookbinder analogy again: the author writes the pages, and the publisher binds them, adds the cover and contents, and hands you a finished book.

## Summary

In this chapter you learned:

- **`CombineTutorial`** is the publisher: it turns in-memory pieces into a finished book on disk, like binding loose chapters with a cover and contents page.
- Its **`prep()`** builds a Mermaid `flowchart TD` diagram from `abstractions` and `relationships`, sanitizing names by removing quotes and truncating edge labels to 30 characters.
- It then assembles **`index.md`** with the project summary, source repository link, diagram, and numbered chapter links in `chapter_order`, using safe filenames like `01_<concept>.md`.
- It appends an attribution footer to each chapter and to `index.md`, then packs the output path, index text, and chapter files onto a tray.
- Its **`exec()`** creates `output/<project_name>/` with `os.makedirs(..., exist_ok=True)` and writes `index.md` plus every chapter file.
- Its **`post()`** stores the result as `shared["final_output_dir"]`, completing the whole tutorial generation pipeline.

That is the final worker, and the final chapter. You began with one command pointing at a repository, and you now know how the tool crawls it, understands it, orders it, writes it, and finally publishes it. Open `output/demo/index.md` and start reading from [Tutorial Flow Orchestration](01_tutorial_flow_orchestration.md) — congratulations, you have just read the very kind of book this project builds.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
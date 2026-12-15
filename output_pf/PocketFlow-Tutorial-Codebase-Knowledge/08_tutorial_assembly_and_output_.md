# Chapter 8: Tutorial Assembly and Output

In [Batch Chapter Writing](07_batch_chapter_writing_.md), the teacher wrote Maya's lessons one by one. Chapter 1, Chapter 2, and Chapter 3 now exist — but only as long strings of Markdown text sitting in `shared["chapters"]` on the clipboard.

Maya cannot open a clipboard. She wants a real folder she can open, read, and publish.

That is the job of the last runner, `CombineTutorial`. It is the **publisher and book binder**.

> Think of a publisher taking drafted chapters, printing a cover and a table of contents, binding everything in order, and putting the finished book on a shelf. The writing is done. Now we assemble it.

## Maya's Problem: Finished Chapters, No Book Yet

After the previous chapter, Maya's clipboard looks like this:

```python
shared["project_name"] = "my-shop"
shared["chapter_order"] = [2, 1, 0]
shared["chapters"] = ["# Chapter 1: Shop Entry Point...", "..."]
shared["relationships"] = {"summary": "**My Shop** is a tiny store...", "details": [...]}
```

She still needs four things:

1. A folder like `output/my-shop/`
2. An `index.md` home page with the summary, a diagram, and a chapter list
3. One file per chapter, like `01_shop_entry_point.md`
4. Filenames that exactly match the links already written *inside* those chapters

That last point is sneaky important. In Chapter 7, the Shopping Cart chapter already contains a link like `[Product Model](03_product_model.md)`. If the publisher now saved that file as `product.md`, the link would break. The publisher must use the *same* naming rule.

## The Big Idea in Plain Words

1. `prep` builds everything in memory: the Mermaid diagram, the full `index.md` text, and a list of chapter files with attribution added.
2. `exec` creates the output folder and writes those strings to disk.
3. `post` writes `shared["final_output_dir"]` so the program knows where the book lives.

Notice what is missing: **there is no LLM call here**. This step is deterministic — same input, same output, every time. No AI guessing, no waiting, no cost. It is just careful string building and file writing.

It follows the same rhythm from [Flow Orchestration and Shared State](02_flow_orchestration_and_shared_state_.md): `prep` reads, `exec` works, `post` writes back.

```mermaid
sequenceDiagram
    participant S as shared
    participant CT as CombineTutorial
    participant FS as output folder
    S->>CT: prep reads chapters, order, summary
    CT->>CT: build Mermaid + index.md in memory
    CT->>FS: exec writes index.md + chapter files
    CT->>S: post writes final_output_dir
```

## Step 1: `prep` — Build the Whole Book in Memory

`prep` reads the finished pieces from the clipboard:

```python
project_name = shared["project_name"]
output_base_dir = shared.get("output_dir", "output")
output_path = os.path.join(output_base_dir, project_name)
# -> "output/my-shop"
```

If Maya used the default from [CLI Entry Point and Configuration](01_cli_entry_point_and_configuration_.md), `output_dir` is `"output"`. Joined with her project name, the destination becomes `output/my-shop`. Nothing is written to disk yet — this is all planning.

`prep` also reads `repo_url`, `relationships`, `chapter_order`, `abstractions`, and `chapters`. Those are all the ingredients the publisher needs.

### 1A. Draw the map from the relationships

Remember the who-uses-whom map from [Relationship Analysis and Project Summary](05_relationship_analysis_and_project_summary_.md)? The publisher turns it into a Mermaid flowchart. First, one box per abstraction:

```python
mermaid_lines = ["flowchart TD"]
for i, abstr in enumerate(abstractions):
    node_id = f"A{i}"
    sanitized_name = abstr["name"].replace('"', "")
    mermaid_lines.append(f'    {node_id}["{sanitized_name}"]')
```

`A0`, `A1`, `A2` are short, safe IDs. The real name goes inside the quotes as the label. Quotes are stripped from the name so they cannot break the Mermaid syntax.

Then, one arrow per relationship, using the label Maya's map already decided:

```python
for rel in relationships_data["details"]:
    edge_label = rel["label"].replace('"', "").replace("\n", " ")
    if len(edge_label) > 30:
        edge_label = edge_label[:27] + "..."
    mermaid_lines.append(f'    A{rel["from"]} -- "{edge_label}" --> A{rel["to"]}')
```

Labels are tidied the same way: no quotes, no newlines, and anything longer than 30 characters is shortened with `...` so the diagram stays readable.

For Maya, that produces this diagram:

```mermaid
flowchart TD
    A0["Product Model"]
    A1["Shopping Cart"]
    A2["Shop Entry Point"]
    A2 -- "Uses" --> A1
    A1 -- "Stores" --> A0
```

Notice the boxes are in abstraction order (`0, 1, 2`), not chapter order. The diagram shows how the system connects, not how to read it. The reading order comes next.

### 1B. Build `index.md` — the book's front page

Now the publisher writes the home page as one long string:

```python
index_content = f"# Tutorial: {project_name}\n\n"
index_content += f"{relationships_data['summary']}\n\n"
index_content += f"**Source Repository:** [{repo_url}]({repo_url})\n\n"
index_content += "```mermaid\n" + mermaid_diagram + "\n```\n\n"
index_content += "## Chapters\n\n"
```

In plain English, the front page is: a title, the friendly project summary from Chapter 5, a link back to the source code, the Mermaid map we just drew, and then a `## Chapters` heading. The summary, names, and labels may already be translated if Maya asked for another language — the fixed headings like `## Chapters` stay in English.

### 1C. The chapter list — and the filename promise

Next, the publisher walks `chapter_order` and adds one numbered link per chapter:

```python
for i, abstraction_index in enumerate(chapter_order):
    abstraction_name = abstractions[abstraction_index]["name"]
    safe_name = "".join(c if c.isalnum() else "_" for c in abstraction_name).lower()
    filename = f"{i+1:02d}_{safe_name}.md"
    index_content += f"{i+1}. [{abstraction_name}]({filename})\n"
```

This is the *exact same* safe-name rule from Chapter 7: keep letters and numbers, turn everything else into `_`, lowercase it, and prefix it with a two-digit chapter number. "Shop Entry Point" at position `0` becomes `01_shop_entry_point.md`. That sameness is deliberate — it guarantees the files saved later match the links already embedded inside earlier chapters.

If an index is out of range or a chapter's content is missing, the code prints a warning and skips that entry instead of crashing the whole book.

### 1D. Stamp attribution on every chapter

Every finished chapter gets a small publisher's stamp at the bottom:

```python
chapter_content = chapters_content[i]
if not chapter_content.endswith("\n\n"):
    chapter_content += "\n\n"
chapter_content += "---\n\nGenerated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)"
chapter_files.append({"filename": filename, "content": chapter_content})
```

The publisher makes sure there is a blank line first, then adds a divider and the "Generated by" line. The same attribution is added to `index.md` at the very end. Each finished chapter is stored as a small bundle: `{"filename": ..., "content": ...}`.

Finally, `prep` returns three things: `output_path`, `index_content`, and the `chapter_files` list. The book is fully built in memory. Nothing has touched the disk yet.

## Step 2: `exec` — Print and Bind to Disk

`exec` has a much simpler job: take the prepared strings and write them as real files.

```python
os.makedirs(output_path, exist_ok=True)
index_filepath = os.path.join(output_path, "index.md")
with open(index_filepath, "w", encoding="utf-8") as f:
    f.write(index_content)
```

`os.makedirs(..., exist_ok=True)` creates `output/my-shop/` if needed, and quietly reuses it if it already exists. Then `index.md` is written with UTF-8 encoding, so translated names and text save correctly.

Then every chapter file is written the same way:

```python
for chapter_info in chapter_files:
    chapter_filepath = os.path.join(output_path, chapter_info["filename"])
    with open(chapter_filepath, "w", encoding="utf-8") as f:
        f.write(chapter_info["content"])
```

That is the whole printing press. No LLM, no prompts, no validation of AI output — because there is no AI output anymore. The strings were already checked in earlier chapters.

## Step 3: `post` — Stamp the Final Location

```python
def post(self, shared, prep_res, exec_res):
    shared["final_output_dir"] = exec_res
    print(f"\nTutorial generation complete! Files are in: {exec_res}")
```

`exec` returns `output_path`, and `post` writes it into the last blank box on Maya's clipboard: `final_output_dir`. That box was created empty back in Chapter 1. Now the relay race is complete — every box is filled.

## What Maya Actually Gets

```text
output/
  my-shop/
    index.md
    01_shop_entry_point.md
    02_shopping_cart.md
    03_product_model.md
```

And her `index.md` reads like a book's first pages:

```markdown
# Tutorial: my-shop

**My Shop** is a tiny *online store*...

## Chapters
1. [Shop Entry Point](01_shop_entry_point.md)
2. [Shopping Cart](02_shopping_cart.md)
3. [Product Model](03_product_model.md)
```

She can open `index.md` in any browser or Markdown viewer, see the map, and click through the chapters in teaching order — the order decided back in [Chapter Ordering](06_chapter_ordering_.md).

## End-to-End: Maya's Run

1. `WriteChapters` filled `shared["chapters"]` with three Markdown strings, containing links like `03_product_model.md`.
2. `CombineTutorial.prep` decided on `output/my-shop`, built the Mermaid flowchart from `relationships["details"]`, and assembled `index.md` with the summary, source link, diagram, and ordered chapter list.
3. Using the same filename rule as Chapter 7, it prepared `01_shop_entry_point.md`, `02_shopping_cart.md`, and `03_product_model.md`, and appended attribution to each.
4. `exec` created the folder and wrote `index.md` plus all chapter files to disk.
5. `post` stored the folder path in `shared["final_output_dir"]` and printed the completion message.

## Conclusion

You now understand the publisher step:

- `CombineTutorial` in `nodes.py` is the final node, and it makes **no LLM call** — it is purely deterministic assembly
- `prep` generates a Mermaid `flowchart TD` from the relationships, sanitizing names and truncating long labels, then builds `index.md` with the title, summary, source link, diagram, and ordered chapter list
- It repeats Chapter 7's exact safe-filename logic, so saved files match links already inside the chapters, and appends "Generated by" attribution to every chapter and to the index
- `exec` creates `output/<project_name>/` and writes `index.md` and each `NN_name.md` file as UTF-8
- `post` writes `shared["final_output_dir"]`, completing the clipboard that started in Chapter 1

The tutorial Maya asked for with one command is now a readable, website-ready folder. The only part of the machine we have not peeked inside yet is the AI engine itself.

Next, in [LLM Calling, Caching, and Provider Abstraction](09_llm_calling__caching__and_provider_abstraction_.md), we will open the hood on `call_llm` and see how every AI step in this book was actually powered.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
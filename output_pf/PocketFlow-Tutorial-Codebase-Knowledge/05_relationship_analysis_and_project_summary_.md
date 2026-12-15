# Chapter 5: Relationship Analysis and Project Summary

In [Core Abstraction Identification](04_core_abstraction_identification_.md), the tour guide picked Maya's landmarks: Product Model, Shopping Cart, and Shop Entry Point. Each landmark got a beginner-friendly name, a description with an analogy, and the files that prove it exists.

But Maya still cannot answer two simple questions:

1. What is this project *overall*, in a few friendly sentences?
2. How do these landmarks talk to each other?

That is the job of the third runner, `AnalyzeRelationships`. It connects the dots.

> Think of it as drawing a **family tree** or a **subway map**. Isolated landmarks become a connected story showing how data and control flow through the system.

## Maya's Problem: Landmarks With No Map

After the previous chapter, Maya's clipboard contains something like this:

```python
shared["abstractions"] = [
    {"name": "Product Model", "description": "Like a recipe card...", "files": [1]},
    {"name": "Shopping Cart", "description": "Like a basket...", "files": [0, 2]},
    {"name": "Shop Entry Point", "description": "Like the shop door...", "files": [0]},
]
```

This list is useful, but it is not yet a story. A beginner reading it still does not know:

- Is Maya's app a shop, a game, or a calculator?
- Does the Shopping Cart create Products, or use them?
- Who starts everything?

`AnalyzeRelationships` must turn the list into two things:

1. A short project `summary`
2. A simplified list of who-uses-whom `relationships`

Later, that summary becomes the introduction of the tutorial, and those relationships become its Mermaid diagram. You will see that in [Tutorial Assembly and Output](08_tutorial_assembly_and_output_.md).

## The Big Idea in Plain Words

1. `prep` packs the abstraction names and descriptions, plus **only their relevant code snippets**, into one context.
2. `exec` sends that context to the LLM and asks for a summary and a simplified relationship list.
3. The prompt insists that **every abstraction appears at least once** in the relationships.
4. `exec` validates the reply strictly: indices must be real, labels must be text.
5. `post` writes the result to `shared["relationships"]`.

It follows the same rhythm from [Flow Orchestration and Shared State](02_flow_orchestration_and_shared_state_.md): `prep` reads, `exec` works, `post` writes back.

```mermaid
sequenceDiagram
    participant S as shared
    participant AR as AnalyzeRelationships
    participant LLM as LLM
    S->>AR: prep reads abstractions + relevant files
    AR->>LLM: summary + relationships prompt
    LLM-->>AR: YAML reply
    AR->>S: post writes relationships
```

Notice there are now **two numbering systems** in play, and keeping them apart is the key to this whole chapter:

- **File indices** from Chapter 4: `0` is `main.py`, `1` is `shop/models.py`, and so on.
- **Abstraction indices** introduced here: `0` is Product Model, `1` is Shopping Cart, `2` is Shop Entry Point.

Relationships use abstraction indices. File snippets use file indices. The code is careful never to mix them up.

## Step 1: `prep` — Pack a Smaller, Smarter Suitcase

`prep` reads only what this node needs from the clipboard:

```python
def prep(self, shared):
    abstractions = shared["abstractions"]
    files_data = shared["files"]
    project_name = shared["project_name"]
    language = shared.get("language", "english")
    use_cache = shared.get("use_cache", True)
    num_abstractions = len(abstractions)
```

`num_abstractions` is the count of landmarks — `3` for Maya. Later validation will use this number to check that relationship indices are real.

Next, it builds a readable menu of abstractions and adds each one to the context with its description:

```python
for i, abstr in enumerate(abstractions):
    file_indices_str = ", ".join(map(str, abstr["files"]))
    info_line = f"- Index {i}: {abstr['name']} (Relevant file indices: [{file_indices_str}])"
    context += info_line + "\n"
    abstraction_info_for_prompt.append(f"{i} # {abstr['name']}")
    all_relevant_indices.update(abstr["files"])
```

For Maya, that menu becomes:

```
0 # Product Model
1 # Shopping Cart
2 # Shop Entry Point
```

This short menu is like the numbered photos from Chapter 4. Instead of spelling long names perfectly, the LLM can simply say `2 # Shop Entry Point` and mean abstraction `2`.

### Only the Relevant Snippets

Chapter 4 sent *every* file to the LLM. This chapter is smarter: it collects the union of all file indices mentioned by any abstraction.

```python
relevant_map = get_content_for_indices(
    files_data, sorted(list(all_relevant_indices))
)
file_context_str = "\n\n".join(
    f"--- File: {idx_path} ---\n{content}"
    for idx_path, content in relevant_map.items()
)
context += file_context_str
```

`all_relevant_indices` is a `set`, so duplicates disappear automatically. File `0` is mentioned by both Shopping Cart and Shop Entry Point, but it is included only once. A file no abstraction claimed — like `README.md` in Maya's example — is left out entirely. That saves time and keeps the LLM focused.

The helper behind this was defined at the top of `nodes.py`:

```python
def get_content_for_indices(files_data, indices):
    content_map = {}
    for i in indices:
        if 0 <= i < len(files_data):
            path, content = files_data[i]
            content_map[f"{i} # {path}"] = content
    return content_map
```

In plain English: "For each file number you give me, look it up safely and hand back its code, labelled like `1 # shop/models.py`."

Finally, `prep` returns a tuple: the packed `context`, the abstraction menu, `num_abstractions`, the project name, the language, and the cache flag.

## Step 2: `exec` — Ask for a Story and a Map

The prompt is built from that packed context:

```python
prompt = f"""
Based on abstractions from `{project_name}`:
{abstraction_listing}
{context}
# ... ask for summary + relationships ...
"""
```

Then it gives the LLM exactly two jobs.

**Job 1: A beginner-friendly summary.** A few sentences about the project's main purpose, using Markdown `**bold**` and *italic* text to highlight important concepts. This text is later pasted directly into the tutorial's opening page, which is why the formatting request matters.

**Job 2: A simplified relationship list.** For each relationship, the LLM must provide:

- `from_abstraction`: the source, like `2 # Shop Entry Point`
- `to_abstraction`: the target, like `1 # Shopping Cart`
- `label`: a brief phrase in just a few words, like `"Uses"`, `"Manages"`, or `"Provides config"`

Two rules keep the map honest and readable:

- Ideally, a relationship should be backed by one abstraction **calling or passing parameters to** another — not just a vague guess.
- **Simplify** and exclude non-important connections. A subway map does not draw every street; it draws the lines that matter.

And the strongest rule in the prompt:

> Make sure EVERY abstraction is involved in at least ONE relationship. Each abstraction index must appear at least once across all relationships.

If Maya asked for `--language spanish`, an extra instruction tells the LLM to write the `summary` and `label` fields in Spanish, since the abstraction names may already be translated from Chapter 4.

A good reply for Maya might look like this:

```yaml
summary: |
  **My Shop** is a tiny *online store* for beginners.
relationships:
  - from_abstraction: 2 # Shop Entry Point
    to_abstraction: 1 # Shopping Cart
    label: "Uses"
  - from_abstraction: 1 # Shopping Cart
    to_abstraction: 0 # Product Model
    label: "Stores"
```

Read that as a story: "The shop door uses the basket, and the basket stores the products." Every index — `0`, `1`, and `2` — appears at least once.

Drawn as a map, it looks like this:

```mermaid
flowchart LR
    A["2 Shop Entry Point"] -- "Uses" --> B["1 Shopping Cart"]
    B -- "Stores" --> C["0 Product Model"]
    A -- "Shows" --> C
```

Isolated landmarks are now a connected family tree. Then the node makes its AI call, using the same cache rule as Chapter 4 — cache only on the first try, so a retry gets a fresh answer:

```python
response = call_llm(
    prompt,
    use_cache=(use_cache and self.cur_retry == 0)
)
```

`call_llm` itself is explained in [LLM Calling, Caching, and Provider Abstraction](09_llm_calling__caching__and_provider_abstraction_.md).

## Step 3: `exec` — Trust, But Verify Strictly

An LLM reply is a draft, not a fact. It might return prose instead of YAML, forget a `label`, or invent abstraction `7` in a project that only has three. So this node checks everything before trusting it.

First, the reply must be a dictionary with both promised keys:

```python
# extract the YAML block, then parse it
data = yaml.safe_load(yaml_str)
if not isinstance(data, dict) or not all(
    k in data for k in ["summary", "relationships"]
):
    raise ValueError("Missing 'summary' or 'relationships'")
```

Then the types must be right — a text summary and a list of relationships:

```python
if not isinstance(data["summary"], str):
    raise ValueError("summary is not a string")
if not isinstance(data["relationships"], list):
    raise ValueError("relationships is not a list")
```

Next, every single relationship must have all three fields, and the label must be text:

```python
for rel in data["relationships"]:
    if not all(k in rel for k in ["from_abstraction", "to_abstraction", "label"]):
        raise ValueError(f"Missing keys: {rel}")
    if not isinstance(rel["label"], str):
        raise ValueError(f"Label is not a string: {rel}")
```

Finally, the most important check — do the abstraction numbers really exist? The code takes the part before `#`, converts it to an integer, and checks it against `num_abstractions` (not the file count from Chapter 4):

```python
from_idx = int(str(rel["from_abstraction"]).split("#")[0].strip())
to_idx = int(str(rel["to_abstraction"]).split("#")[0].strip())
if not (0 <= from_idx < num_abstractions and 0 <= to_idx < num_abstractions):
    raise ValueError(f"Invalid index: from={from_idx}, to={to_idx}")
```

If anything fails, raising `ValueError` lets PocketFlow retry the whole node instead of letting a broken map poison later chapters.

Valid relationships are tidied into a shorter shape — `from_abstraction` becomes `from`, and `to_abstraction` becomes `to` — because that is the shape later nodes expect:

```python
validated_relationships.append({
    "from": from_idx,
    "to": to_idx,
    "label": rel["label"],
})
# ... after the loop ...
return {"summary": data["summary"], "details": validated_relationships}
```

## Step 4: `post` — Write the Map to the Clipboard

```python
def post(self, shared, prep_res, exec_res):
    shared["relationships"] = exec_res
```

Maya's clipboard now has a new filled box:

```python
shared["relationships"] = {
    "summary": "**My Shop** is a tiny *store*...",
    "details": [
        {"from": 2, "to": 1, "label": "Uses"},
        {"from": 1, "to": 0, "label": "Stores"},
    ],
}
```

Two boxes are ready for their next jobs: [Chapter Ordering](06_chapter_ordering_.md) will use this summary and these connections to decide the best teaching order, and the final assembly step will use the summary as the tutorial introduction and `details` to draw the Mermaid diagram.

## End-to-End: Maya's Run

1. `IdentifyAbstractions` filled `shared["abstractions"]` with Maya's three landmarks.
2. `AnalyzeRelationships.prep` built the `0 # Product Model` menu and collected only files `0`, `1`, and `2` — each once.
3. `exec` asked the LLM for a bold-and-italic summary plus simplified who-uses-whom relationships, with every abstraction appearing at least once.
4. The LLM replied in YAML. The node checked the dictionary shape, the text summary, the list, every label, and that every index was between `0` and `2`.
5. Valid relationships were renamed to `from` / `to` / `label` and stored under `details`.
6. `post` wrote the result to `shared["relationships"]`.

## Conclusion

You now understand the map-drawing step:

- `AnalyzeRelationships` in `nodes.py` connects the dots between the abstractions found earlier
- `prep` feeds the LLM abstraction names, descriptions, and **only** their relevant code snippets, using the `get_content_for_indices` helper
- `exec` asks for a beginner-friendly `summary` and a simplified `relationships` list, insisting every abstraction appears at least once
- Validation checks the dictionary shape, the summary and label types, and that every `from` / `to` index is a real abstraction number
- `post` stores `{"summary": ..., "details": [...]}` in `shared["relationships"]`, ready to power both the tutorial introduction and its diagram

No chapters have been ordered or written yet. But the landmarks now have a story and a map — and that story is exactly what the next runner needs.

Next, in [Chapter Ordering](06_chapter_ordering_.md), we will use this map to decide which landmark a beginner should visit first.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
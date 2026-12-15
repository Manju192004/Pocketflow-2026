# Chapter 4: Core Abstraction Identification

In [Repository Crawling and File Fetching](03_repository_crawling_and_file_fetching_.md), the librarian `FetchRepo` filled Maya's desk with the right books from `./my-shop`. Now those books are just sitting there, in no particular order.

Maya still has a problem: *which* ideas are worth teaching first?

That is the job of the second runner, `IdentifyAbstractions`. It is the **first AI brain** in the project — the first node that actually calls an LLM.

> Think of it like a tour guide scanning a whole city and picking the five landmarks a first-time visitor must see. Not every street corner gets a stop. Only the places that help you understand the whole city.

## Maya's Problem: A Desk Full of Files

Maya's shop app might contain files like these:

```python
shared["files"] = [
    ("main.py", "from shop.models import Product ..."),
    ("shop/models.py", "class Product: ..."),
    ("shop/cart.py", "class Cart: ..."),
    ("README.md", "# My Shop ..."),
]
```

A beginner does not need a chapter for every single file. Some files are tiny helpers. Some files belong together as one idea. For example, `Product` in `shop/models.py` and the way products are shown in `main.py` might together be one core concept: **Product Model**.

`IdentifyAbstractions` must decide:

1. What are the top 5 to 10 core concepts?
2. What is each concept, in beginner-friendly words?
3. Which files prove that concept exists?

The result becomes the foundation for everything later: [Relationship Analysis and Project Summary](05_relationship_analysis_and_project_summary_.md), [Chapter Ordering](06_chapter_ordering_.md), and [Batch Chapter Writing](07_batch_chapter_writing_.md). If the tour guide picks the wrong landmarks, the whole tour will be wrong.

## The Big Idea in Plain Words

Here is the whole step without code:

1. `prep` packs every fetched file into one long text, giving each file a number: `0`, `1`, `2`, and so on.
2. `exec` sends that packed text to the LLM in one prompt and asks for the top core abstractions.
3. The LLM replies with a structured YAML list: a `name`, a `description`, and `file_indices` for each idea.
4. `exec` validates that reply carefully before trusting it.
5. `post` writes the clean result to `shared["abstractions"]`.

Numbering the files is the key trick. It is like numbering photos in an album. Instead of asking the tour guide to spell a long path perfectly, we can say: "Point to photo 1." Short numbers are easier for the LLM to copy, and much easier for our code to check.

```mermaid
sequenceDiagram
    participant S as shared
    participant IA as IdentifyAbstractions
    participant LLM as LLM
    S->>IA: prep reads files
    IA->>LLM: prompt with numbered files
    LLM-->>IA: YAML reply
    IA->>IA: validate names + indices
    IA->>S: post writes abstractions
```

Notice the rhythm is the same one from [Flow Orchestration and Shared State](02_flow_orchestration_and_shared_state_.md): `prep` reads, `exec` works, `post` writes back.

## Step 1: `prep` — Pack Every File With a Number

`prep` reads only what this node needs from the clipboard:

```python
def prep(self, shared):
    files_data = shared["files"]
    project_name = shared["project_name"]
    language = shared.get("language", "english")
    # ... use_cache, max_abstraction_num ...
    return (context, file_listing, len(files_data), ...)
```

`max_abstraction_num` comes from `--max-abstractions` in [CLI Entry Point and Configuration](01_cli_entry_point_and_configuration_.md). Its default is `10`, which is why the prompt will ask for the top 5 to 10 ideas.

Next, it builds one big context string. Every file gets a header with its index:

```python
for i, (path, content) in enumerate(files_data):
    entry = f"--- File Index {i}: {path} ---\n{content}\n\n"
    context += entry
    file_info.append((i, path))
```

In plain English: "File 0 is `main.py`, here is all its code. File 1 is `shop/models.py`, here is all its code." Now the LLM can refer to files simply by number.

It also builds a short menu of those numbers for the prompt:

```python
file_listing_for_prompt = "\n".join(
    [f"- {idx} # {path}" for idx, path in file_info]
)
# "- 0 # main.py"
# "- 1 # shop/models.py"
```

This menu is the tour guide's map. It reminds the LLM exactly which numbers exist, so it does not invent number `99` for a project that only has four files.

## Step 2: `exec` — Ask the LLM for Landmarks

First, there is a small language detail. If Maya asked for `--language spanish`, the names and descriptions should come back in Spanish. The code only adds that instruction when the language is not English:

```python
if language.lower() != "english":
    language_instruction = f"IMPORTANT: Generate name/description in {language}..."
```

Then comes the main prompt. Simplified, it looks like this:

```python
prompt = f"""
For the project `{project_name}`:
Codebase Context:
{context}
Identify the top 5-{max_abstraction_num} core abstractions...
# ... name, description, file_indices ...
"""
```

The real prompt asks for three things for each abstraction:

1. A concise `name`, like `Product Model`
2. A beginner-friendly `description` of around 100 words, with a simple analogy
3. A list of `file_indices`, like `1 # shop/models.py`

That analogy request is deliberate. A description like "a product is like a recipe card that lists its name, price, and ingredients" will later help the chapter writer teach Maya's visitors. This node is not just finding names — it is writing the first draft of each explanation.

Then the node makes its first AI call:

```python
response = call_llm(
    prompt,
    use_cache=(use_cache and self.cur_retry == 0)
)
```

`call_llm` is explained in [LLM Calling, Caching, and Provider Abstraction](09_llm_calling__caching__and_provider_abstraction_.md). For now, notice the cache rule: use the cache only on the first try. If this node has to retry, we want a fresh answer, not the same cached mistake again.

For Maya, a good LLM reply might look like this:

```yaml
- name: |
    Product Model
  description: |
    A product is like a recipe card...
  file_indices:
    - 1 # shop/models.py
```

The LLM was told to reply in YAML — a neat, readable list format that Python can turn back into real data. The `# shop/models.py` part after the number is just a helpful comment for the LLM. Our code only needs the number before the `#`.

## Step 3: `exec` — Trust, But Verify

An LLM reply is a draft, not a fact. It might forget a field, return prose instead of YAML, or point to file `99` that does not exist. So `IdentifyAbstractions` checks everything before accepting it.

First, it pulls the YAML block out of the reply and parses it:

```python
yaml_str = response.strip().split("```yaml")[1].split("```")[0].strip()
abstractions = yaml.safe_load(yaml_str)
if not isinstance(abstractions, list):
    raise ValueError("LLM Output is not a list")
```

If the reply is not a list, something went wrong. Raising an error is useful here: in `flow.py` this node was created with `max_retries=5, wait=20`, so PocketFlow will try again instead of letting a bad reply poison later chapters.

Next, every item must have all three keys, with the right types:

```python
if not all(k in item for k in ["name", "description", "file_indices"]):
    raise ValueError(f"Missing keys: {item}")
if not isinstance(item["name"], str):
    raise ValueError("Name is not a string")
# ... same checks for description and file_indices ...
```

In plain English: "You promised me a name, a description, and file numbers. No missing pieces, no wrong types."

Then comes the most important check — do the file numbers really exist?

```python
if isinstance(idx_entry, str) and "#" in idx_entry:
    idx = int(idx_entry.split("#")[0].strip())
# idx could also be a plain int
if not (0 <= idx < file_count):
    raise ValueError(f"Invalid file index {idx}")
```

The LLM might reply with a plain `1`, or with `"1 # shop/models.py"`. The code handles both by taking the part before `#`. Then it checks that the number is between `0` and the last real file. A hallucinated index fails here, loudly, instead of quietly breaking a later chapter.

Finally, the node tidies the numbers and keeps only the fields later nodes need:

```python
item["files"] = sorted(list(set(validated_indices)))
validated_abstractions.append({
    "name": item["name"],
    "description": item["description"],
    "files": item["files"],
})
```

`set` removes duplicates, `sorted` puts them in order, and `file_indices` is renamed to the shorter `files`. From now on, that is the name every later node expects.

## Step 4: `post` — Write the Landmarks to the Clipboard

```python
def post(self, shared, prep_res, exec_res):
    shared["abstractions"] = exec_res
```

That one line fills the next blank box on Maya's clipboard:

```python
shared["abstractions"] = [
    {"name": "Product Model", "description": "Like a recipe card...", "files": [1]},
    {"name": "Shopping Cart", "description": "Like a basket...", "files": [0, 2]},
]
```

Each landmark now has a beginner-friendly name, a short analogy-rich description, and the exact numbered files that belong to it. Later nodes will use those numbers to fetch the right code again — no guessing, no re-reading the whole project.

## End-to-End: Maya's Run

1. `FetchRepo` filled `shared["files"]` with Maya's numbered files.
2. `IdentifyAbstractions.prep` packed all that code into one context and built the `- 0 # main.py` menu.
3. `exec` asked the LLM for the top 5 to 10 core abstractions, each with a name, a ~100-word description, and file indices.
4. The LLM replied in YAML. The node checked the list shape, the three keys, the string types, and that every index really exists.
5. Any failure raised `ValueError`, triggering a retry with a fresh, uncached call.
6. `post` wrote the validated list to `shared["abstractions"]`.

## Conclusion

You now understand the tour guide step:

- `IdentifyAbstractions` in `nodes.py` is the first node that calls the LLM
- `prep` packs every file into one prompt with numbered indices and a short index menu
- `exec` asks for the top 5 to 10 abstractions, each with a name, a beginner-friendly description with an analogy, and `file_indices`
- `exec` validates the YAML reply: list shape, required keys, string types, and that every index is in range
- `post` stores the clean result as `shared["abstractions"]`, with `files` holding sorted, deduplicated indices

No chapters exist yet, and no relationships have been drawn. But now the project has a short, trusted list of landmarks worth teaching — and every later step will build on that list.

Next, in [Relationship Analysis and Project Summary](05_relationship_analysis_and_project_summary_.md), we will look at how those landmarks connect to each other and write a short summary of Maya's whole shop.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
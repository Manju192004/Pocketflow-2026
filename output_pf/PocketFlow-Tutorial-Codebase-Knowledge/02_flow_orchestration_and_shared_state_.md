# Chapter 2: Flow Orchestration and Shared State

In [CLI Entry Point and Configuration](01_cli_entry_point_and_configuration_.md), we met Maya and the friendly receptionist, `main.py`. It filled out a shared intake form called `shared` with her choices.

But filling out a form does not build a tutorial by itself. Who does the actual work? In what order? And how does each worker pass its result to the next one?

That is exactly what this chapter explains.

## Maya's One Command, Six Workers

Maya ran one command:

```bash
python main.py --dir ./my-shop
```

Behind that simple command is a small assembly line of six workers:

1. Fetch files from her folder
2. Find the core ideas in the code
3. Explain how those ideas relate
4. Put the ideas in a teaching order
5. Write a chapter for each idea
6. Save everything as Markdown files

Without a plan, `main.py` would have to call each worker itself, remember the order, pass data around by hand, and handle retries if the AI failed. That would get messy very fast.

Instead, this project uses a **relay race** design:

- The **runners** are called *nodes*. Each runner does one job.
- The **baton** is the `shared` dictionary. It is passed from runner to runner.
- The **race organizer** is the *Flow*. It only decides who runs next, and what happens if someone stumbles.

No runner calls another runner directly. They only talk to the baton. That keeps everything simple, testable, and reusable.

```mermaid
flowchart LR
    A["main.py seeds shared"] --> B["FetchRepo"]
    B --> C["IdentifyAbstractions"]
    C --> D["AnalyzeRelationships"]
    D --> E["OrderChapters"]
    E --> F["WriteChapters"]
    F --> G["CombineTutorial"]
```

This chain is the skeleton of the whole project. The rest of the tutorial fills in what each runner does.

## The Big Idea in Plain Words

Think of `shared` as a clipboard with labeled boxes:

- `repo_url` and `local_dir`: where is the code?
- `files`: the code files, filled in later
- `abstractions`: the core ideas, filled in later
- `chapters`: the written chapters, filled in later

`main.py` creates the clipboard and writes the first boxes. Then the Flow hands the same clipboard to the first node. That node reads what it needs, does its job, writes a new box, and passes the clipboard on.

Let us walk through it without code first:

1. `main.py` builds `shared` and asks `flow.py` for a ready-made Flow.
2. `main.py` runs the Flow with `shared`.
3. The Flow calls the first node, `FetchRepo`. It reads `shared`, fetches files, and writes them back to `shared["files"]`.
4. The Flow calls the next node with the *same* `shared`. It reads `files`, does its job, and writes a new result.
5. This repeats until the last node writes `final_output_dir`.

```mermaid
sequenceDiagram
    participant Main as main.py
    participant Flow as Flow
    participant Node as Current Node
    participant S as shared dict
    Main->>Flow: run(shared)
    Flow->>Node: prep, exec, post
    Node->>S: write result
```

Notice who is in charge: `main.py` starts the race, the Flow runs it, and nodes just do their leg. Nodes never need to know who comes before or after them.

## Let's Peek Inside `flow.py`

All of the race planning lives in one small file, `flow.py`, inside a function called `create_tutorial_flow()`.

### 1. Create the runners

First, it creates each node as an object:

```python
fetch_repo = FetchRepo()
identify_abstractions = IdentifyAbstractions(max_retries=5, wait=20)
# ... other nodes created the same way ...
combine_tutorial = CombineTutorial()
```

Notice `max_retries=5, wait=20`. That means: "If this step fails, try again up to 5 times, waiting 20 seconds between tries." PocketFlow handles that retrying for us, so node code does not need its own retry loops. We will see why retries matter for AI calls in [LLM Calling, Caching, and Provider Abstraction](09_llm_calling__caching__and_provider_abstraction_.md).

### 2. Link them with `>>`

Next, it links the runners in order:

```python
fetch_repo >> identify_abstractions
identify_abstractions >> analyze_relationships
# ... keep chaining in order ...
write_chapters >> combine_tutorial
```

Read `>>` as **"then"**. It is not math here. `fetch_repo >> identify_abstractions` means "after `fetch_repo` finishes, run `identify_abstractions` next."

This is the whole pipeline in four lines. Want a different order? Change this chain. No node code needs to change.

### 3. Mark the starting line

Finally, it creates the Flow and says where to start:

```python
tutorial_flow = Flow(start=fetch_repo)
return tutorial_flow
```

`Flow` is provided by PocketFlow. It does not do tutorial work itself. It only controls the order and the retries. That separation is the point: the Flow is the organizer, the nodes are the workers.

## How `main.py` Hands Over the Baton

Remember the clipboard from Chapter 1? Here is a simplified version of what `main.py` seeds before the race starts:

```python
shared = {
    "repo_url": args.repo,
    "local_dir": args.dir,
    "files": [],         # filled later
    "abstractions": [],  # filled later
}
```

The empty lists are blank boxes waiting to be filled. Later nodes will write into them.

Then `main.py` does only two things with the Flow:

```python
tutorial_flow = create_tutorial_flow()
tutorial_flow.run(shared)
```

That is it. `main.py` does not call `FetchRepo` itself. It does not know the details of chapter writing. It just builds the clipboard, gets the race plan, and says "go."

## Inside a Node: `prep`, `exec`, `post`

Every node follows the same three-step rhythm. This rhythm is what makes nodes easy to understand and test.

### Step 1: `prep` — read from the baton

`prep` receives `shared` and picks out only what this node needs:

```python
def prep(self, shared):
    # READ what you need from shared
    files_data = shared["files"]
    return files_data
```

Think of this as a runner looking at the clipboard before starting their leg: "Okay, I have the files. Now I can work."

### Step 2: `exec` — do the work

`exec` receives only what `prep` returned. Notice it does *not* receive `shared` directly:

```python
def exec(self, prep_res):
    # DO the work using only prep_res
    # ... call the LLM, check the result ...
    return validated_abstractions
```

This separation is helpful. The actual work — like calling an AI or reading files — stays focused, and `exec` simply returns a result.

### Step 3: `post` — write back to the baton

Finally, `post` receives `shared` again and writes the result back:

```python
def post(self, shared, prep_res, exec_res):
    # WRITE the result back to shared
    shared["abstractions"] = exec_res
```

Now the next node will see that new box filled in. The baton has moved forward.

Here is how `shared` grows during Maya's run:

| Moment | New box filled | Written by |
|---|---|---|
| Start | `files` is empty | `main.py` |
| After leg 1 | `files` has her code | [Repository Crawling and File Fetching](03_repository_crawling_and_file_fetching_.md) |
| After leg 2 | `abstractions` has core ideas | [Core Abstraction Identification](04_core_abstraction_identification_.md) |
| After leg 3 | `relationships` explains connections | [Relationship Analysis and Project Summary](05_relationship_analysis_and_project_summary_.md) |
| After leg 4 | `chapter_order` is decided | [Chapter Ordering](06_chapter_ordering_.md) |
| After leg 5 | `chapters` contains the writing | [Batch Chapter Writing](07_batch_chapter_writing_.md) |
| After leg 6 | `final_output_dir` points to output | [Tutorial Assembly and Output](08_tutorial_assembly_and_output_.md) |

Each node only reads the boxes it needs and writes the box it owns. Nobody reaches into another node's private work.

## Why This Design Is So Beginner-Friendly

This relay design gives us three gifts:

**1. Loose coupling.** Nodes never call each other directly. If we replace one runner, the rest of the race still works, because they only share the baton.

**2. Testability.** To test one node, you can hand it a tiny fake `shared` dictionary by hand and check what it writes back. You do not need to run the whole pipeline.

**3. Reusability.** Because the order lives in `flow.py` with `>>`, you can reorder, remove, or add steps in one place without editing every node.

And PocketFlow's `Flow` stays small and boring on purpose: it controls order and retries, while nodes contain all the real tutorial logic.

## Conclusion

You now understand the skeleton that connects the whole project:

- `main.py` seeds a `shared` dictionary — the baton
- `flow.py` creates each node and links them with `>>`
- PocketFlow's `Flow(start=...)` only controls order and retries
- Each node follows `prep` (read), `exec` (work), and `post` (write back)
- Nodes never call each other directly, so they stay loosely coupled, testable, and reusable

Maya typed one command, but behind the scenes a well-organized relay race carried her clipboard from worker to worker until a finished tutorial appeared.

Next, in [Repository Crawling and File Fetching](03_repository_crawling_and_file_fetching_.md), we will meet the first runner, `FetchRepo`, and see how it fills the first big box in `shared`: all of Maya's files.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
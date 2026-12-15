# Chapter 1: Tutorial Flow Orchestration

Welcome! Let's start with the big picture before looking at any details.

## The Problem: Turning Code Into a Tutorial

Imagine you point this tool at a brand-new GitHub repository:

```bash
python main.py --repo https://github.com/example/demo
```

You expect it to return a folder full of friendly Markdown chapters explaining the project.

But that is a lot of steps, and they must happen in the right order:

1. Get the files from the repo
2. Find the important concepts in those files
3. Understand how those concepts relate
4. Decide a good learning order
5. Write a chapter for each concept
6. Save everything as a finished tutorial

You cannot write chapters before you know what concepts exist. You cannot order chapters before you know how they relate.

This is like a **recipe** — you chop vegetables before you cook them — or a **factory conveyor belt** — a car body gets wheels before it gets painted. If we tried to do everything in one giant function, it would be messy and hard to change.

The solution in this project is a **Flow**: a small assembly line that runs each step, one after another, in order.

## Meet the Workers and the Assembly Line

Think of two key ideas:

- **Nodes are workers.** Each node does *one* job. For example, one worker only fetches files, another only writes chapters.
- **The Flow is the manager.** It makes sure Worker 1 finishes, then hands the result to Worker 2, then Worker 3, and so on.

Here is the whole assembly line at a glance:

```mermaid
flowchart LR
    A[FetchRepo] --> B[IdentifyAbstractions]
    B --> C[AnalyzeRelationships]
    C --> D[OrderChapters]
    D --> E[WriteChapters]
    E --> F[CombineTutorial]
```

Let's name each worker:

1. **FetchRepo** — crawls the repo and collects files. See [Repository Crawling](03_repository_crawling.md).
2. **IdentifyAbstractions** — asks an LLM to find the core concepts. See [Core Abstraction Identification](05_core_abstraction_identification.md).
3. **AnalyzeRelationships** — asks how those concepts connect. See [Relationship Analysis](06_relationship_analysis.md).
4. **OrderChapters** — puts the concepts in a beginner-friendly order. See [Chapter Ordering](07_chapter_ordering.md).
5. **WriteChapters** — writes one chapter per concept. See [Chapter Writing](08_chapter_writing.md).
6. **CombineTutorial** — saves all chapters to disk. See [Tutorial Assembly and Output](09_tutorial_assembly_and_output.md).

All workers pass information to each other through one shared notebook, called **shared state**. Think of it like a relay race baton, or a clipboard passed down the conveyor belt. We will explore that notebook in [Shared State](02_shared_state.md), but for now just know: every node reads from it and writes to it.

## How You Use It

You do not run the workers yourself. You ask `main.py` to build the assembly line and run it.

In simplified form, `main.py` does this:

```python
from flow import create_tutorial_flow

shared = {"repo_url": "https://github.com/example/demo", "files": []}
tutorial_flow = create_tutorial_flow()
tutorial_flow.run(shared)
```

Line by line:

- `create_tutorial_flow()` builds the assembly line and returns it. It does not run anything yet.
- `shared` is the starting notebook. It already contains things like `repo_url`, and empty lists like `"files": []` that workers will fill in later.
- `tutorial_flow.run(shared)` starts the belt at the first worker and lets it run to the end.

After a successful run, the notebook has been filled in:

```python
print(shared["final_output_dir"])
# output/demo
print(len(shared["chapters"]))
# 7
```

So the *input* is a mostly-empty notebook with settings, and the *output* is the same notebook now full of results, plus Markdown files saved on disk.

## What Happens Under the Hood?

When you call `run(shared)`, PocketFlow (the small framework this project uses) does the boring-but-important work for you:

1. It starts at the first node, `FetchRepo`.
2. `FetchRepo` reads `shared`, does its job, and writes results back into `shared`.
3. PocketFlow then automatically moves to the next node connected with `>>`.
4. This repeats until `CombineTutorial` finishes.
5. If an LLM node fails — for example, the service is busy — PocketFlow can retry it automatically.

Here is that conversation in a simple diagram:

```mermaid
sequenceDiagram
    participant M as main.py
    participant F as Flow
    participant N as Nodes
    M->>F: run(shared)
    F->>N: FetchRepo runs first
    N-->>F: shared files are filled
    F->>N: LLM nodes run in order
    N-->>F: chapters ready, CombineTutorial saves
```

In the middle step, the LLM nodes run one after another: identify, analyze, order, then write. They are grouped here just to keep the picture simple.

## Building the Flow in `flow.py`

Now let's look inside the factory function that builds this assembly line. A **factory function** is just a function whose job is to build something and return it.

### Step 1: Import the workers

```python
from pocketflow import Flow
from nodes import (
    FetchRepo, IdentifyAbstractions,
    AnalyzeRelationships, OrderChapters,
    WriteChapters, CombineTutorial
)
```

`Flow` comes from PocketFlow. The other names are the worker classes defined elsewhere. `flow.py` does not do the work itself — it only assembles the team.

### Step 2: Create one instance of each worker

```python
fetch_repo = FetchRepo()
identify_abstractions = IdentifyAbstractions(max_retries=5, wait=20)
analyze_relationships = AnalyzeRelationships(max_retries=5, wait=20)
order_chapters = OrderChapters(max_retries=5, wait=20)
write_chapters = WriteChapters(max_retries=5, wait=20)
combine_tutorial = CombineTutorial()
```

Notice the pattern:

- LLM-powered workers get `max_retries=5, wait=20`. That means: "If this fails, try again up to 5 times, waiting 20 seconds between tries." LLMs can be slow or temporarily unavailable, so this safety net is very helpful. Those workers talk to the model through the [LLM Client Abstraction](04_llm_client_abstraction.md).
- `FetchRepo` and `CombineTutorial` get no retry settings. They mostly work with local files, so retrying an LLM is not needed.
- `WriteChapters` is special: in the real code it is a *BatchNode*, meaning it repeats its writing job once for each chapter. We will see that in [Chapter Writing](08_chapter_writing.md).

### Step 3: Connect the workers with `>>`

```python
fetch_repo >> identify_abstractions
identify_abstractions >> analyze_relationships
analyze_relationships >> order_chapters
order_chapters >> write_chapters
write_chapters >> combine_tutorial
```

Read `>>` as an arrow that means "then go to". It is not math here — PocketFlow gives `>>` this special meaning.

This one block defines the entire route. To change the order of the tutorial builder, you would mostly change these lines.

### Step 4: Return a ready-to-run Flow

```python
def create_tutorial_flow():
    # ... workers created and connected above ...
    tutorial_flow = Flow(start=fetch_repo)
    return tutorial_flow
```

`Flow(start=fetch_repo)` tells PocketFlow: "When I run, begin at `FetchRepo`." The function then returns that Flow so `main.py` can call `.run(shared)` whenever it is ready.

That is the whole trick. `flow.py` is short because PocketFlow handles the sequential execution, the passing of shared state, and the retries. This file only defines *who* works and *in what order*.

## Summary

In this chapter you learned:

- A **Flow** is an assembly line that runs steps in a fixed order, like a recipe.
- **Nodes** are single-job workers: fetch, identify, analyze, order, write, and combine.
- The `>>` operator connects workers so each one's output feeds the next through shared state.
- `create_tutorial_flow()` in `flow.py` simply builds and returns the Flow; `main.py` decides when to run it.
- PocketFlow handles retries and passing the shared notebook between workers.

Next, we will open that shared notebook and see exactly what information travels from worker to worker. Continue to [Shared State](02_shared_state.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
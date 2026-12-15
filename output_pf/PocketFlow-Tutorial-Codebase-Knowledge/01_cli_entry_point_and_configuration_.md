# Chapter 1: CLI Entry Point and Configuration

Welcome! This is the very first chapter, so we will start at the front door of the project.

Imagine you have a codebase — maybe your own little app — and you wish someone would turn it into a friendly tutorial for you. You should not need to edit Python files or understand the internals to do that. You should just type one command, and the program does the rest.

That one command is handled by `main.py`. It is the **front door** users actually touch.

## A Concrete Example: Maya and Her Shop App

Meet Maya. She built a small shop app in a folder called `./my-shop`. She wants a tutorial from it.

She runs just this:

```bash
python main.py --dir ./my-shop
```

That is her whole job. Behind the scenes, `main.py` will:

1. Check what she asked for
2. Fill in sensible defaults for anything she did not specify
3. Write everything onto a shared "intake form"
4. Hand that form to the rest of the system to do the real work

At the end, later steps will create a tutorial in an `output` folder. Maya never had to touch the deeper code.

> Think of `main.py` like a friendly receptionist. You walk in, say what you need, the receptionist fills out a form for you, then hands you to the right departments.

## The Options You Can Pass In

The receptionist can understand a few choices. You do not need all of them — defaults cover most cases.

| Option | What it means | Default |
|---|---|---|
| `--repo` | URL of a public GitHub repo | You must pick `--repo` **or** `--dir` |
| `--dir` | Path to a local folder | You must pick `--repo` **or** `--dir` |
| `-n`, `--name` | Project name | Derived from the repo/folder later |
| `-t`, `--token` | GitHub token | `GITHUB_TOKEN` environment variable |
| `-o`, `--output` | Where to put the tutorial | `./output` |
| `-i`, `--include` | File patterns to include, like `'*.py'` | Common code files |
| `-e`, `--exclude` | File patterns to skip, like `'tests/*'` | Tests, builds, venvs, etc. |
| `-s`, `--max-size` | Skip files larger than this, in bytes | `100000` (about 100KB) |
| `--language` | Language for the tutorial | `english` |
| `--no-cache` | Turn off LLM caching | Caching is enabled |
| `--max-abstractions` | Max core ideas to find | `10` |

LLM here just means the AI model used later. For now, you only need to know these choices are collected in one place.

## What Happens, Step by Step

Before looking at code, here is the story in plain words:

1. You run `python main.py ...`
2. `main.py` reads your command-line choices.
3. It checks that you picked exactly one source: `--repo` **or** `--dir`.
4. It fills in defaults for choices you left blank.
5. It looks for a GitHub token if needed, quietly checking an environment variable.
6. It builds a dictionary called `shared` — the intake form.
7. It prints a friendly starting message.
8. It asks `flow.py` to build the tutorial flow, then runs that flow with `shared`.

That flow is explained in [Flow Orchestration and Shared State](02_flow_orchestration_and_shared_state_.md). For now, just picture a chain of workers passing the same clipboard from desk to desk.

```mermaid
sequenceDiagram
    participant You
    participant Main as main.py
    participant Flow as tutorial flow
    You->>Main: python main.py --dir ./my-shop
    Main->>Main: fill shared dict with defaults
    Main->>Flow: run(shared)
```

Maya only talks to `main.py`. `main.py` talks to the flow. The flow talks to the workers.

## Let's Peek Inside `main.py`

### 1. Choosing the Front Door: `--repo` or `--dir`

You must give exactly one source. A local folder *or* a GitHub repo, not both, not neither.

```python
source_group = parser.add_mutually_exclusive_group(required=True)
source_group.add_argument("--repo", help="URL of the public GitHub repository.")
source_group.add_argument("--dir", help="Path to local directory.")
```

`parser` is from Python's built-in `argparse` tool. It reads words after your command. "Mutually exclusive" is a fancy way of saying: pick one door.

### 2. Sensible Defaults, So You Don't Have to Think

If Maya does not say which files to include, the program guesses smartly: common code files.

```python
DEFAULT_INCLUDE_PATTERNS = {
    "*.py", "*.js", "*.ts", "*.go", "*.md",
    "*Dockerfile", "*.yaml",
}
```

The real list is longer, but the idea is the same. It covers Python, JavaScript, TypeScript, Go, docs, and config files.

It also has a skip list, like a bouncer at the door:

```python
DEFAULT_EXCLUDE_PATTERNS = {
    "*venv/*", "*node_modules/*", ".git/*",
    "*tests/*", "*.log",
}
```

We skip virtual environments, installed packages, Git internals, tests, and logs. Those would only make the tutorial noisy and slow.

### 3. Other Friendly Options

Here are a few more choices the receptionist writes down:

```python
parser.add_argument("-n", "--name", help="Project name (optional)")
parser.add_argument("-t", "--token", help="GitHub token (optional)")
parser.add_argument("-o", "--output", default="output")
parser.add_argument("-s", "--max-size", type=int, default=100000)
```

Notice `default="output"` and `default=100000`. If you say nothing, these values are used automatically.

Language, caching, and how many core ideas to find work the same way:

```python
parser.add_argument("--language", default="english")
parser.add_argument("--no-cache", action="store_true")
parser.add_argument("--max-abstractions", type=int, default=10)
```

`--no-cache` is a flag: if you type it, it becomes `True`. Later, `main.py` flips it to mean "caching enabled" by default.

### 4. Finding the GitHub Token Quietly

For public repos, GitHub may ask for a token to avoid rate limits. You can pass `-t`, or hide it in an environment variable named `GITHUB_TOKEN`. The file also calls `dotenv.load_dotenv()` to load a local `.env` file if you have one.

```python
github_token = None
if args.repo:
    github_token = args.token or os.environ.get('GITHUB_TOKEN')
```

In plain English: "If this is a repo, use the token I typed, otherwise use the one from the environment." If neither exists, the program just warns you and continues.

### 5. Filling the Intake Form: The `shared` Dictionary

This is the most important idea in this chapter. `main.py` builds one dictionary called `shared` and passes it to every later step.

First, your inputs:

```python
shared = {
    "repo_url": args.repo,
    "local_dir": args.dir,
    "project_name": args.name,
    "github_token": github_token,
    "output_dir": args.output,
}
```

If `args.name` is `None`, that is okay. A later worker will derive the name from the folder or repo URL. You will see that in [Repository Crawling and File Fetching](03_repository_crawling_and_file_fetching_.md).

Next, the patterns and settings. If you gave your own include/exclude patterns, those win. Otherwise, the defaults from earlier are used:

```python
    "include_patterns": set(args.include) if args.include else DEFAULT_INCLUDE_PATTERNS,
    "exclude_patterns": set(args.exclude) if args.exclude else DEFAULT_EXCLUDE_PATTERNS,
    "max_file_size": args.max_size,
    "language": args.language,
    "use_cache": not args.no_cache,
    "max_abstraction_num": args.max_abstractions,
```

This one line pattern — "use mine if I gave one, else use the default" — is what makes the command easy for beginners but flexible for advanced users.

Finally, empty placeholders for results that do not exist yet:

```python
    "files": [],
    "abstractions": [],
    "relationships": {},
    "chapter_order": [],
    "chapters": [],
    "final_output_dir": None
```

Think of these as blank boxes on the form. Later departments will fill them in as they work. This shared clipboard idea is the heart of the next chapter.

### 6. Handing Off to the Flow

`main.py` prints a starting message so you know it heard you:

```python
print(f"Starting tutorial generation for: {args.repo or args.dir}")
print(f"LLM caching: {'Disabled' if args.no_cache else 'Enabled'}")
```

Then it does *not* build the tutorial itself. It asks `flow.py` for a ready-made flow:

```python
fetch_repo = FetchRepo()
identify_abstractions = IdentifyAbstractions(max_retries=5, wait=20)
# ... other nodes ...
tutorial_flow = Flow(start=fetch_repo)
```

This is a simplified peek at `flow.py`. It creates worker nodes and connects them in a chain, starting with `FetchRepo`. `main.py` stays simple because this job is delegated.

Finally, `main.py` runs that flow with the clipboard:

```python
tutorial_flow = create_tutorial_flow()
tutorial_flow.run(shared)
```

And at the very bottom of the file:

```python
if __name__ == "__main__":
    main()
```

This means: "Only start when someone runs this file directly from the command line." That is the standard Python way to make a front door.

## Why Centralize Everything Here?

Putting defaults and choices in `main.py` has three beginner-friendly benefits:

- **One command to reproduce everything:** Same command, same defaults, same tutorial.
- **Simple workers later:** Nodes just read `shared`. They do not need to parse command-line arguments themselves.
- **Easy to customize:** Want Spanish? Add `--language spanish`. Want fewer files? Change `--include` and `--exclude`.

The receptionist does the paperwork once, so every department can focus on its own job.

## Conclusion

You now understand the front door of the project:

- `main.py` parses `--repo` or `--dir` and other options with `argparse`
- It supplies sensible default include/exclude patterns and settings
- It finds a GitHub token from an argument or environment variable
- It builds the initial `shared` dictionary — the intake form
- It creates the flow from `flow.py` and runs it

Maya only typed one command, but she got a complete, well-filled form handed to the right workers.

Next, in [Flow Orchestration and Shared State](02_flow_orchestration_and_shared_state_.md), we will follow that clipboard as it passes from worker to worker, and see how the whole chain is connected.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
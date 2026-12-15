# Chapter 4: LLM Client Abstraction

Welcome back! In [Repository Crawling](03_repository_crawling.md), `FetchRepo` acted as a librarian and delivered a neat stack of files into `shared["files"]`. Now the next workers need to *talk to an AI* about those files.

If you need a refresher on where those workers sit in the assembly line, revisit [Tutorial Flow Orchestration](01_tutorial_flow_orchestration.md). The LLM-powered workers are the middle steps: identify, analyze, order, and write.

## The Problem: Many AI Services, Many Plug Shapes

Here is our central use case:

```bash
python main.py --repo https://github.com/example/demo
```

After crawling, the next worker wants to ask an **LLM** — a Large Language Model, an AI that reads text and writes text — a question like:

> "Find the most important concepts in this project."

That question sent to the model is called a **prompt**. The text answer that comes back is the **response**.

But *which* LLM should answer? This project can use:

- **Google Gemini** in the cloud
- **Ollama** running locally on your own laptop
- **xAI** or other cloud services

Each service wants a slightly different thing: a different web address, a different login key, a different software kit. If every node had to handle all of those differences itself, the code would be messy and hard to change.

Think of international travel. Your phone charger has one plug shape, but hotels in other countries have different sockets. A **power adapter** lets you keep using your charger everywhere. Or think of a **phone translator**: you speak one language, the other person speaks another, and the translator in the middle handles the conversion.

That is exactly what `call_llm` in `utils/call_llm.py` does. Nodes just ask a question in one simple way, and this adapter quietly talks to whichever service is configured behind the scenes.

## The Big Picture: One Simple Function for Everyone

The whole idea fits in one picture:

```mermaid
flowchart TD
    A["Node: call_llm(prompt)"] --> B{"Gemini vars present?"}
    B -->|yes| C["Gemini via Vertex AI or API key"]
    B -->|no| D["OpenAI-compatible: Ollama / xAI"]
    C --> E["Log response + save cache"]
    D --> E
    E --> F["Return plain text to Node"]
```

Every caller gets the same deal:

- **In:** a prompt string, plus an optional `use_cache` on/off switch
- **Out:** a plain text response string

The caller never needs to know whether Gemini, Ollama, or xAI answered.

## A Dummy Example, Start to Finish

Imagine `IdentifyAbstractions` wants to find the core concepts. Here is the conversation, step by step:

```mermaid
sequenceDiagram
    participant N as Node
    participant C as call_llm
    participant Cache as llm_cache.json
    participant P as Provider
    participant LLM as LLMService
    N->>C: call_llm(prompt)
    C->>Cache: exact prompt found?
    Cache-->>C: no, cache miss
    C->>P: send prompt to chosen service
    P->>LLM: ask the model
    LLM-->>P: response text
    P-->>C: response text
    C->>Cache: save prompt -> response
    C-->>N: return text
```

In plain English:

1. A node calls `call_llm(prompt)`.
2. `call_llm` checks the cache — have we asked this exact question before?
3. On a miss, it picks a provider based on environment variables and sends the prompt there.
4. The provider returns text, which is logged and saved to the cache.
5. The node receives plain text and continues its own job, like checking that the answer is valid YAML.

Now let's see how you actually use it.

## How You Use It: Just Ask, Get Text Back

From a node's point of view, calling the LLM is boringly simple:

```python
prompt = "Find the core concepts in this project..."
response = call_llm(prompt)
print(response)
# "Tutorial Flow Orchestration, Shared State, ..."
```

You build a prompt string, pass it in, and get a response string back. No API keys, no web addresses, no provider names in this code.

In the real nodes, the call looks like this:

```python
response = call_llm(prompt, use_cache=(use_cache and self.cur_retry == 0))
```

That one line hides an important detail. `use_cache` comes from `shared["use_cache"]` in [Shared State](02_shared_state.md) — it is the `--no-cache` setting you chose on the command line. And `self.cur_retry == 0` means "only use the cache on the first try."

Why disable the cache on retries? Suppose the LLM gave a malformed answer the first time, and PocketFlow automatically retries the node. If the retry returned the *same cached bad answer*, it would fail again in exactly the same way. A retry should get a fresh chance, so it bypasses the cache. You will see this same pattern in [Core Abstraction Identification](05_core_abstraction_identification.md), [Relationship Analysis](06_relationship_analysis.md), [Chapter Ordering](07_chapter_ordering.md), and [Chapter Writing](08_chapter_writing.md).

## Under the Hood Part 1: Choosing the Road

Settings like API keys are not written directly in the code. They live in **environment variables** — named settings kept outside the code, usually in a `.env` file that `load_dotenv()` reads at startup. Keeping secrets there means you can change providers without touching any Python code.

First, `call_llm` decides which road to take:

```python
def get_llm_provider():
    provider = os.getenv("LLM_PROVIDER")
    if not provider and (os.getenv("GEMINI_PROJECT_ID") or os.getenv("GEMINI_API_KEY")):
        provider = "GEMINI"
    return provider
```

In plain English: if you explicitly set `LLM_PROVIDER`, that wins. Otherwise, if any Gemini settings are present, default to Gemini. If neither is set, the generic road below will complain loudly that `LLM_PROVIDER` is required — which is good, because a clear error beats a silent wrong answer.

### Road 1: Google Gemini

If Gemini is chosen, there are two ways to log in, checked in this order:

```python
if os.getenv("GEMINI_PROJECT_ID"):
    client = genai.Client(vertexai=True, project=os.getenv("GEMINI_PROJECT_ID"))
elif os.getenv("GEMINI_API_KEY"):
    client = genai.Client(api_key=os.getenv("GEMINI_API_KEY"))
else:
    raise ValueError("Set GEMINI_PROJECT_ID or GEMINI_API_KEY")
```

A project ID means "call Gemini through Vertex AI," Google's cloud platform, using a location that defaults to `us-central1`. An API key is the simpler direct key. Either way, you end up with a `client` object ready to ask questions.

Then the actual question is sent:

```python
model = os.getenv("GEMINI_MODEL", "gemini-2.5-pro-exp-03-25")
response = client.models.generate_content(model=model, contents=[prompt])
return response.text
```

The model name also comes from an environment variable, with a sensible default. The prompt goes in as `contents`, and `response.text` — just the plain text answer — comes back out. That text is all the caller ever sees.

### Road 2: Any OpenAI-Compatible Endpoint

If Gemini is not chosen, `call_llm` falls back to a generic method. Many providers — Ollama, xAI, and others — offer an **OpenAI-compatible** endpoint: they all accept the same web address shape and the same JSON message format. So one piece of code can talk to all of them.

The settings follow a simple naming pattern based on the provider name:

| Setting | Meaning | Example |
|---|---|---|
| `LLM_PROVIDER` | Which generic service to use | `OLLAMA` or `XAI` |
| `{provider}_MODEL` | Model name on that service | `llama3` or `grok-beta` |
| `{provider}_BASE_URL` | Base web address, no endpoint yet | `http://localhost:11434` |
| `{provider}_API_KEY` | Login key, optional for local services | `sk-...` |

So for Ollama, the code looks for `OLLAMA_MODEL` and `OLLAMA_BASE_URL`. For xAI, it looks for `XAI_MODEL` and `XAI_BASE_URL`. Same code, different sticky notes:

```python
provider = os.environ.get("LLM_PROVIDER")  # e.g. "OLLAMA"
model = os.environ.get(f"{provider}_MODEL")
base_url = os.environ.get(f"{provider}_BASE_URL")
api_key = os.environ.get(f"{provider}_API_KEY", "")
url = f"{base_url.rstrip('/')}/v1/chat/completions"
```

The standard endpoint `/v1/chat/completions` is appended to whatever base address you provided. If a required setting like the model is missing, the code raises a `ValueError` naming the exact missing variable — very beginner-friendly debugging.

Next, the prompt is packed into a small JSON payload and sent with an HTTP POST request:

```python
payload = {
    "model": model,
    "messages": [{"role": "user", "content": prompt}],
    "temperature": 0.7,
}
response = requests.post(url, headers=headers, json=payload)
return response.json()["choices"][0]["message"]["content"]
```

`messages` is the standard chat format: one message, from the "user" (us), containing our prompt. `temperature` is a creativity dial set to `0.7`. An `Authorization` header with the API key is added only if a key exists, which is why local Ollama works without one. The answer text is dug out of the returned JSON and handed back as a plain string — exactly like the Gemini road.

If the network fails, errors are translated into friendly messages:

```python
except requests.exceptions.ConnectionError:
    raise Exception(f"Failed to connect to {provider} API. Check your network.")
except requests.exceptions.Timeout:
    raise Exception(f"Request to {provider} API timed out.")
```

These exceptions are what trigger PocketFlow's automatic retries from Chapter 1. A temporary network hiccup becomes "try again in 20 seconds," not a crashed program.

## Under the Hood Part 2: Logging and Caching

`call_llm` has two bonus superpowers that apply no matter which road was taken.

### Logging: A Diary of Every Conversation

Every prompt and response is written to a dated log file:

```python
log_directory = os.getenv("LOG_DIR", "logs")
os.makedirs(log_directory, exist_ok=True)
log_file = os.path.join(log_directory, f"llm_calls_{datetime.now().strftime('%Y%m%d')}.log")
logger.info(f"PROMPT: {prompt}")
logger.info(f"RESPONSE: {response_text}")
```

So after a run you can open `logs/llm_calls_20250101.log` and read exactly what was asked and exactly what came back, timestamped. When an LLM answer looks strange, this diary is the first place to look — no guessing about what the node sent.

### Caching: Remembering Good Answers

LLM calls are slow and can cost money, so successful answers are saved in `llm_cache.json`, keyed by the *exact* prompt text:

```python
def load_cache():
    try:
        with open(cache_file, 'r') as f:
            return json.load(f)
    except:
        return {}
```

If the file does not exist yet, this simply returns an empty dictionary — a fresh notebook with no saved answers.

Before calling any provider, `call_llm` checks that notebook:

```python
if use_cache:
    cache = load_cache()
    if prompt in cache:
        logger.info(f"RESPONSE: {cache[prompt]}")
        return cache[prompt]
```

If the exact same prompt was asked before, the saved answer is returned instantly — no network call at all. Even one changed character counts as a different question, which keeps things predictable.

After a successful provider call, the new answer is added and saved:

```python
if use_cache:
    cache = load_cache()  # reload to avoid overwrites
    cache[prompt] = response_text
    save_cache(cache)
return response_text
```

Notice the order: the cache is only updated *after* a successful response. If the provider fails and raises an exception, nothing bad gets saved. And remember the retry rule from earlier — on a retry, nodes pass `use_cache=False`, so a failed attempt gets a genuinely fresh answer instead of replaying the old one.

This makes rerunning the whole tutorial much faster and cheaper: unchanged prompts are answered from disk, and only new or changed prompts hit the network.

## Why This Design Is Nice

- **Swap providers by changing settings only.** Point `LLM_PROVIDER` at Ollama for free local runs, or set Gemini variables for cloud quality — no node code changes.
- **Nodes stay simple and identical.** Every LLM node just builds a prompt and calls `call_llm(prompt)`. The messy provider details live in one file.
- **Easy to debug.** The dated log file shows every prompt and response, and missing-variable errors name exactly what to fix.
- **Cheap and fast reruns.** The cache in `llm_cache.json` replays exact previous answers instantly.
- **Retry-friendly.** Friendly exceptions feed PocketFlow's retry logic, and retries deliberately bypass the cache for a fresh attempt.

It is the power adapter idea again: one familiar plug shape for every caller, and all the translation happens quietly inside `utils/call_llm.py`.

## Summary

In this chapter you learned:

- **`call_llm(prompt, use_cache=True)`** in `utils/call_llm.py` is a universal adapter: nodes ask a question and get plain text back, without caring which service answered.
- If Gemini environment variables are present, it calls **Google Gemini** via Vertex AI (`GEMINI_PROJECT_ID`) or an API key (`GEMINI_API_KEY`).
- Otherwise, it calls any **OpenAI-compatible endpoint** like Ollama or xAI, using `{provider}_MODEL`, `{provider}_BASE_URL`, and an optional `{provider}_API_KEY`, posting to `/v1/chat/completions`.
- Every prompt and response is **logged** to a dated file in `logs/`, and successful answers are **cached** in `llm_cache.json` keyed by the exact prompt.
- Nodes **disable the cache on retries**, so a failed attempt gets a fresh answer instead of the same cached mistake.

Now that we have a safe, cacheable way to talk to an AI, the next worker can finally ask its first big question about your code. Continue to [Core Abstraction Identification](05_core_abstraction_identification.md) to watch `IdentifyAbstractions` put `call_llm` to work.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
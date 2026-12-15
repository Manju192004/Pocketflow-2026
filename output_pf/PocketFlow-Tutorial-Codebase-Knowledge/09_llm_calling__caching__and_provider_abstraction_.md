# Chapter 9: LLM Calling, Caching, and Provider Abstraction

Welcome back! In [Tutorial Assembly and Output](08_tutorial_assembly_and_output_.md), Maya finally received her finished tutorial folder. The publisher had no AI work left to do — it only assembled strings into files.

But one machine is still hidden under the hood. Every earlier AI node kept saying the same magic line: `call_llm(prompt)`. What actually happens inside that line?

That is this final chapter's job.

> Think of `call_llm` in `utils/call_llm.py` as a **smart concierge with a notebook**. You ask a question, the concierge first checks the notebook — "Have I answered this exact question before?" If yes, instant answer from memory. If no, the concierge calls the right specialist, writes the answer in the notebook, and logs the whole conversation.

## Maya's Problem: Four Workers, Many Expensive Questions

Maya's tutorial needed AI help in several places:

- Finding core ideas in [Core Abstraction Identification](04_core_abstraction_identification_.md)
- Drawing relationships in [Relationship Analysis and Project Summary](05_relationship_analysis_and_project_summary_.md)
- Ordering chapters in [Chapter Ordering](06_chapter_ordering_.md)
- Writing every chapter in [Batch Chapter Writing](07_batch_chapter_writing_.md)

All of those workers do the same simple thing:

```python
response = call_llm(prompt, use_cache=True)
```

They hand over a long prompt text and get a text answer back. They do not know which AI company answered, they do not check a cache themselves, and they do not write logs themselves.

Without this one doorway, every worker would need its own API code, Maya would pay full price for the exact same question on every re-run, switching from Gemini to a local model would mean editing four files, and debugging a bad AI reply would be guesswork. `call_llm` solves all of that in one place with three jobs:

1. **Log** every prompt and response
2. **Cache** answers in a notebook file, keyed by the exact prompt
3. **Route** new questions to the right provider — Gemini, or any OpenAI-compatible provider

## The Big Idea in Plain Words

1. A node calls `call_llm(prompt)`.
2. The concierge logs the prompt.
3. If caching is on and this exact prompt is in `llm_cache.json`, it returns the saved answer immediately — no network, no waiting, no cost.
4. Otherwise, it picks a provider from environment variables and sends the prompt there.
5. It logs the response, saves it to the notebook, and returns it.

```mermaid
sequenceDiagram
    participant N as Node
    participant C as call_llm
    participant P as Provider
    N->>C: call_llm(prompt)
    C->>C: log + check llm_cache.json
    C->>P: only on cache miss
    P-->>C: response text
    C-->>N: return saved or new text
```

Notice the provider is only contacted on a cache miss. That one picture is the whole chapter — the rest is how each step is built in `utils/call_llm.py`.

## Job 1: Log Everything

At the top of `utils/call_llm.py`, the file prepares a daily log:

```python
load_dotenv()
log_directory = os.getenv("LOG_DIR", "logs")
os.makedirs(log_directory, exist_ok=True)
log_file = os.path.join(log_directory, f"llm_calls_{datetime.now().strftime('%Y%m%d')}.log")
```

In plain English: read a local `.env` file for secrets, make a `logs` folder if needed, and pick a file named by today's date, like `logs/llm_calls_20250115.log`. A new file each day keeps history tidy.

Then it sets up the logger that writes to that file:

```python
logger = logging.getLogger("llm_logger")
logger.setLevel(logging.INFO)
file_handler = logging.FileHandler(log_file, encoding='utf-8')
logger.addHandler(file_handler)
```

This logger is used everywhere below. Whenever `call_llm` logs a prompt or a response, it lands in that daily file. When an AI reply fails validation in earlier chapters — wrong YAML, a bad index, a missing label — Maya can open the log and see exactly what was asked and what came back. No guessing.

## Job 2: Check the Notebook — the JSON Cache

The notebook is a single JSON file. Its name is set at the top:

```python
cache_file = "llm_cache.json"
def load_cache():
    try:
        with open(cache_file, 'r') as f:
            return json.load(f)
    except:
        return {}
```

`load_cache()` reads the notebook into a Python dictionary. If the file does not exist yet, or cannot be read, it quietly returns an empty dictionary `{}` — like opening a brand-new notebook. That is why the very first run works even though no cache file exists.

Saving works the other way:

```python
def save_cache(cache):
    try:
        with open(cache_file, 'w') as f:
            json.dump(cache, f)
    except:
        logger.warning("Failed to save cache")
```

`save_cache(cache)` writes the whole dictionary back to `llm_cache.json` as JSON. If writing fails, it warns in the log instead of crashing the tutorial.

### The key is the exact prompt

The cache is a dictionary where the **key is the entire prompt text** and the value is the response text:

```json
{
  "Identify top abstractions for my-shop...": "- name: Product Model..."
}
```

That exactness matters. If Maya re-runs the tutorial with the same files, the prompt is byte-for-byte identical, so it is a hit. If she changes one line of code, the prompt changes, so it is a miss and a fresh answer is requested. Like a notebook indexed by the exact wording of each question.

### Checking before calling

Inside `call_llm`, the check happens before any provider is contacted:

```python
if use_cache:
    cache = load_cache()
    if prompt in cache:
        logger.info(f"RESPONSE: {cache[prompt]}")
        return cache[prompt]
```

Read it step by step: if caching is enabled, load the notebook; if this prompt is already a key, log the saved response and return it right away. The function ends there — no API call at all.

After a fresh answer arrives, the concierge writes it into the notebook:

```python
if use_cache:
    cache = load_cache()
    cache[prompt] = response_text
    save_cache(cache)
return response_text
```

It reloads the cache first so it does not overwrite answers saved by other calls, adds the new `prompt -> response_text` pair, saves, and finally returns the text to the node that asked.

Two friendly details connect this to earlier chapters. First, `--no-cache` from [CLI Entry Point and Configuration](01_cli_entry_point_and_configuration_.md) flows into `shared["use_cache"]`, and nodes pass that flag here — so Maya can force all-fresh answers. Second, nodes call with `use_cache=(use_cache and self.cur_retry == 0)`: on a retry, caching is bypassed on purpose, so a failed first answer is not served again from the notebook. PocketFlow's retry idea from [Flow Orchestration and Shared State](02_flow_orchestration_and_shared_state_.md) works together with this rule.

## Job 3: Route to the Right Specialist — Provider Abstraction

"Provider abstraction" is a fancy phrase for a simple idea: **hide which AI company is behind one function**, like a wall socket hiding which power plant is behind it. Nodes plug into `call_llm`; only this file knows the wiring.

```mermaid
flowchart TD
    A["call_llm needs a provider"] --> B{"Provider is GEMINI?"}
    B -->|yes| C["Gemini helper"]
    B -->|no| D["OpenAI-compatible helper"]
    C --> E["Return response text"]
    D --> E
```

First, the file decides who the provider is:

```python
def get_llm_provider():
    provider = os.getenv("LLM_PROVIDER")
    if not provider and (os.getenv("GEMINI_PROJECT_ID") or os.getenv("GEMINI_API_KEY")):
        provider = "GEMINI"
    return provider
```

In plain English: if `LLM_PROVIDER` is set in the environment, respect it. Otherwise, if Gemini credentials are present, assume `"GEMINI"`. That default is friendly — set up Gemini keys and everything just works, with no extra setting.

Then `call_llm` dispatches:

```python
provider = get_llm_provider()
if provider == "GEMINI":
    response_text = _call_llm_gemini(prompt)
else:
    response_text = _call_llm_provider(prompt)
```

Gemini goes to its own helper. Everything else — Ollama, XAI, or any similar service — goes to one generic helper. The nodes never see this choice.

### Specialist A: Google Gemini

Gemini can be reached two ways, and the helper tries the cloud way first:

```python
if os.getenv("GEMINI_PROJECT_ID"):
    # Vertex AI: project + location (default us-central1)
    client = genai.Client(vertexai=True, project=..., location=...)
elif os.getenv("GEMINI_API_KEY"):
    client = genai.Client(api_key=os.getenv("GEMINI_API_KEY"))
```

Vertex AI means calling Gemini through Google Cloud, identified by a project ID and a location. The API-key way is the simpler direct key. If neither is set, the helper raises a clear `ValueError` telling Maya exactly what is missing.

Once the client exists, the actual call is tiny:

```python
model = os.getenv("GEMINI_MODEL", "gemini-2.5-pro-exp-03-25")
response = client.models.generate_content(model=model, contents=[prompt])
return response.text
```

The model name comes from `GEMINI_MODEL`, defaulting to a strong Gemini model chosen for code understanding. The helper sends the prompt and returns just the response text — a plain string, exactly what nodes expect.

### Specialist B: Any OpenAI-Compatible Provider

Many providers — Ollama running on Maya's own laptop, XAI, and others — speak the same simple dialect: send a POST request to `/v1/chat/completions` with a model name and a message, get a reply back. Because they share that dialect, one generic helper serves them all.

The trick is naming. The provider name builds the other environment variable names:

```python
provider = os.environ.get("LLM_PROVIDER")
model_var = f"{provider}_MODEL"
base_url_var = f"{provider}_BASE_URL"
api_key_var = f"{provider}_API_KEY"
```

So `LLM_PROVIDER=OLLAMA` automatically looks for `OLLAMA_MODEL`, `OLLAMA_BASE_URL`, and `OLLAMA_API_KEY`. One pattern, many providers.

It then reads those values and checks the required ones:

```python
model = os.environ.get(model_var)
base_url = os.environ.get(base_url_var)
api_key = os.environ.get(api_key_var, "")
if not model or not base_url:
    raise ValueError(f"{model_var} / {base_url_var} required")
```

Model and base URL are required; the API key defaults to an empty string because a local provider like Ollama often needs no key at all.

Next, it builds the request address and headers:

```python
url = f"{base_url.rstrip('/')}/v1/chat/completions"
headers = {"Content-Type": "application/json"}
if api_key:
    headers["Authorization"] = f"Bearer {api_key}"
```

The endpoint is appended to whatever base URL Maya configured, and an `Authorization` header is added only when a key exists.

The payload is the standard shape those providers expect:

```python
payload = {
    "model": model,
    "messages": [{"role": "user", "content": prompt}],
    "temperature": 0.7,
}
```

One user message containing our prompt, plus a temperature of `0.7` — a middle setting that is creative enough for friendly explanations but not so random that the format breaks.

Finally, it sends the request and extracts the text:

```python
response = requests.post(url, headers=headers, json=payload)
response.raise_for_status()
logger.info("RESPONSE:\n%s", json.dumps(response.json(), indent=2))
return response.json()["choices"][0]["message"]["content"]
```

`requests.post` sends it, the raw JSON response is logged for debugging, and the last line digs the reply text out of the standard `choices[0].message.content` shape and returns it as a plain string — the same kind of string the Gemini helper returns. That sameness is the whole point of the abstraction.

Network problems are turned into friendly errors:

```python
except requests.exceptions.ConnectionError:
    raise Exception("Failed to connect. Check your network.")
except requests.exceptions.Timeout:
    raise Exception("Request timed out.")
```

HTTP errors, timeouts, and bad JSON are wrapped similarly, with provider details when available. Raising is useful, not scary: PocketFlow retries the node, and the retry bypasses the cache as you saw earlier.

### Switching Providers Without Touching Node Code

Because everything is chosen by environment variables (loaded from `.env` by `load_dotenv()` at the top of the file), Maya switches specialists by editing only her `.env`:

| Goal | Set these variables |
|---|---|
| Gemini via Vertex AI | `GEMINI_PROJECT_ID`, optionally `GEMINI_LOCATION`, `GEMINI_MODEL` |
| Gemini via API key | `GEMINI_API_KEY`, optionally `GEMINI_MODEL` |
| Ollama on her laptop | `LLM_PROVIDER=OLLAMA`, `OLLAMA_MODEL`, `OLLAMA_BASE_URL` |
| XAI | `LLM_PROVIDER=XAI`, `XAI_MODEL`, `XAI_BASE_URL`, `XAI_API_KEY` |

No node file changes. That is provider abstraction paying off: the concierge re-routes, the workers never notice.

### Try the Concierge by Itself

The file even has a tiny self-test at the bottom:

```python
if __name__ == "__main__":
    test_prompt = "Hello, how are you?"
    response1 = call_llm(test_prompt, use_cache=False)
    print(f"Response: {response1}")
```

Running `python utils/call_llm.py` sends one test question with caching off, so Maya always gets a fresh live answer. A handy way to check her keys and provider setup before a full tutorial run.

## End-to-End: Maya's Run

1. On Maya's first run, [Core Abstraction Identification](04_core_abstraction_identification_.md) calls `call_llm`. The prompt is logged, the cache file is empty, so the concierge routes to Gemini via Vertex AI, logs the reply, and saves `prompt -> response` in `llm_cache.json`.
2. Later nodes repeat the same pattern — each prompt logged, each new answer cached.
3. Maya re-runs the same command with unchanged code. Every prompt matches the notebook exactly, so every answer returns instantly from cache: no API calls, no waiting, no cost.
4. Maya edits one shop file. Only the prompts containing that file change; those miss the cache and get fresh answers, while unchanged prompts still hit.
5. If she sets `LLM_PROVIDER=OLLAMA` with a local model instead, steps 1–4 work identically — only the specialist behind the concierge changed.

## Conclusion

You now understand the AI engine that powered the whole tour:

- `call_llm` in `utils/call_llm.py` is the single doorway every node uses — nodes pass a prompt string and receive a response string
- It **logs** every prompt and response to a dated file in `logs/`, so any AI reply can be inspected later
- It **caches** answers in `llm_cache.json`, keyed by the exact prompt text, returning repeat answers instantly and saving fresh ones after a miss — with `--no-cache` and retry-bypass rules keeping it honest
- It **abstracts providers**: Gemini via Vertex AI project or API key through `_call_llm_gemini`, and any OpenAI-compatible provider such as Ollama or XAI through `_call_llm_provider`, all chosen by environment variables for provider, model, base URL, and key

From the front door in [CLI Entry Point and Configuration](01_cli_entry_point_and_configuration_.md), through the relay of workers, to the publisher in [Tutorial Assembly and Output](08_tutorial_assembly_and_output_.md), and finally to this concierge — you have now seen every part of how one simple command becomes a friendly tutorial. Thank you for walking through Maya's shop with us; the whole tour is complete.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
# Chapter 1: FrigateConfig & CameraConfig

Welcome! Frigate watches cameras, detects people and cars, records video, and draws zones. But before any of that can happen, something has to answer a simple question:

> "What cameras do we have, and how should each one behave?"

That something is **FrigateConfig & CameraConfig** — the master blueprint for the whole system, like a building's floor plan that every other part reads.

## Our central example: Maya's two cameras

Maya installs Frigate with two cameras:

- `front_door` — a busy street, so she wants detection at 10 frames per second (fps)
- `backyard` — quiet, so 5 fps is fine

She writes this in a YAML file called `config.yaml`:

```yaml
# config.yaml (simplified)
detect:
  fps: 5
cameras:
  front_door:
    detect:
      fps: 10
  backyard: {} # inherits fps: 5
```

Notice she only wrote `fps: 5` once, globally. The backyard inherits it. Only the front door overrides it.

Later, Maya makes a typo and Frigate won't start normally. How does the app still open an editor so she can fix it? That rescue trick is part of this chapter too.

Without one shared blueprint, every page would have to guess camera names, sizes, and settings — and a typo could crash everything with no way to recover.

## Key ideas in plain English

### 1. FrigateConfig is the whole building

`FrigateConfig` is the top-level object. It contains global defaults and a dictionary of cameras.

A *dictionary* here means an object keyed by name, like `cameras["front_door"]`, not a list you have to search.

In the frontend mirror, in `web/src/types/frigateConfig.ts`, it looks like this (trimmed):

```ts
export interface FrigateConfig {
  version: string;
  safe_mode: boolean;
  detect: { fps: number };
  cameras: { [name: string]: CameraConfig };
  // ...record, motion, objects, ui...
}
```

This says: "A FrigateConfig has a version, a safe_mode flag, some global defaults like `detect`, and `cameras` where each name maps to a CameraConfig."

The real file is much longer — it also mirrors `record`, `mqtt`, `go2rtc`, `ui`, `auth`, and more. The idea is the same.

### 2. CameraConfig is one camera's floor plan

Each camera gets its own complete section:

```ts
export interface CameraConfig {
  name: string;
  friendly_name: string;
  detect: { fps: number; width: number };
  motion: { threshold: number };
  record: { enabled: boolean };
  zones: { [zone: string]: { coordinates: string } };
}
```

So a camera is not just a video URL. It bundles `detect`, `motion`, `record`, `objects`, `zones`, `ffmpeg`, `live`, and more. When a page needs zones, it reads them from its camera. When it needs recording rules, it reads `record` from the same place.

Zones get their own deep dive in [Zones, Masks & Polygon Canvas](08_zones__masks___polygon_canvas_.md).

### 3. Global defaults, per-camera overrides

Think of global settings like a house rule: "Quiet after 10pm." A specific room can override it: "Except the nursery."

```mermaid
flowchart TD
  G["Global detect.fps = 5"] --> B["backyard: inherits 5"]
  G --> F["front_door: overrides to 10"]
  F --> U["UI / recorder reads 10"]
  B --> U
```

The backend fills in the inherited values before the frontend ever sees them. By the time the UI reads `front_door.detect.fps`, it is simply `10`. It does not need to check the global value itself.

### 4. Two mirrors of the same blueprint

There are two definitions that must agree:

- **Backend (Python):** Pydantic models. Pydantic is a Python tool that checks types, fills defaults, and rejects bad values. This is the boss.
- **Frontend (TypeScript):** Interfaces in `frigateConfig.ts`. These do not run checks at runtime — they describe the shape so the editor can autocomplete and catch mistakes while you code.

If the backend says `fps` is a number, the frontend mirror says `fps: number`. Same floor plan, drawn in two languages.

### 5. Fetch once, pass pieces down

Most pages do not fetch the config themselves over and over. They fetch it once via SWR — a frontend caching library — under the shared key `"config"`, then pass pieces down as props:

```ts
const { data: config } =
  useSWR<FrigateConfig>("config");
const frontDoor = config?.cameras["front_door"];
const fps = frontDoor?.detect.fps; // 10
```

The key `"config"` is magic: every component using that same key shares one cached copy. One page fetch serves the live view, the settings pages, and the sidebar. A child component just receives `camera={frontDoor}` from its parent.

### 6. safe_mode: the rescue key

If Maya's YAML is broken, the backend cannot build a normal FrigateConfig. Instead of showing a blank crash page, it returns a minimal config with `safe_mode: true`.

The frontend still loads, the Config Editor still opens, and Maya can fix the raw file. Think of it as a spare key under the mat — normally unused, vital in an emergency.

## What happens step-by-step

```mermaid
sequenceDiagram
    participant Page as Page
    participant SWR as SWR Cache
    participant API as Backend API
    participant Py as Pydantic Config
    Page->>SWR: useSWR("config")
    SWR->>API: GET /api/config (once)
    API->>Py: validate YAML
    Py-->>Page: FrigateConfig JSON
```

1. Maya saves `config.yaml`.
2. The backend parses it with the Pydantic `FrigateConfig` model. Defaults are filled, camera overrides are applied, typos are caught.
3. The backend serves the finished object as JSON.
4. The first page to need it calls `useSWR("config")`. SWR fetches once and caches it.
5. Every other component reuses that cache and receives only the slice it needs, like one camera.

If step 2 fails, the backend serves a safe_mode version instead, and step 4 still works.

## Deeper look at the real files

### The backend is the source of truth

`generate_config_translations.py` proves this. It imports the Python model and asks it to describe itself:

```python
from frigate.config.config import FrigateConfig
for name in FrigateConfig.model_fields:
    schema = FrigateConfig.model_json_schema()
    # title/description -> UI translation files
```

`model_json_schema()` turns the Pydantic model into a JSON Schema — a machine-readable description of the shape. That one schema powers UI labels, editor validation, and later the forms in [Schema-Driven Configuration Forms](07_schema_driven_configuration_forms_.md).

In `web/src/hooks/use-config-schema.ts`, the frontend fetches that schema separately from the values:

```ts
export function useConfigSchema() {
  const { data: schema } =
    useSWR<RJSFSchema>("config/schema.json");
  return schema;
}
```

Remember the difference: `"config"` is the *values* (fps is 10). `"config/schema.json"` is the *shape* (fps must be a number). The hook then extracts just one section — global or camera-level — for a form to render.

### The editor and safe_mode

In `web/src/pages/ConfigEditor.tsx`, the editor fetches both the parsed config and the raw text:

```ts
const { data: config } =
  useSWR<FrigateConfig>("config");
const { data: rawConfig } =
  useSWR<string>("config/raw");
```

`config` tells it "are we in safe_mode?" `rawConfig` is the exact YAML text Maya wrote, typo and all, shown in the Monaco editor.

When safe_mode is on, the editor immediately tries to validate that raw text so Maya sees errors without pressing Save first:

```tsx
if (config?.safe_mode && rawConfig) {
  axios.post("config/save?save_option=saveonly", rawConfig)
    .catch(e => setError(e.response.data.message));
}
```

If the save succeeds, she fixed it. If not, the error message appears above the editor. No crash, no blank page — just a repair shop.

## Summary

You now have the mental model for the whole tutorial:

- `FrigateConfig` is the master blueprint; `CameraConfig` is one camera's plan inside it.
- The backend Pydantic model is authoritative; the TypeScript types in `frigateConfig.ts` mirror it.
- Cameras inherit global values unless they override them.
- Pages fetch `"config"` once via SWR and pass pieces down.
- `safe_mode` plus `"config/raw"` keeps a broken file editable.

Almost every later chapter reads from this blueprint. Next, we will see who is allowed to read which parts of it in [Auth, Roles & Per-Camera Access](02_auth__roles___per_camera_access_.md).

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
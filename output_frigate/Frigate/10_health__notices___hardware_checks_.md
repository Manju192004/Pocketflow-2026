# Chapter 10: Health, Notices & Hardware Checks

Welcome back! In [Profiles & Runtime Overrides](09_profiles___runtime_overrides_.md), Maya's `front_door` could wear a Night jacket, and settings forms honestly flagged where live state drifted from YAML.

Now Maya asks a bigger question:

> "Everything is configured — but how do I know if something is quietly broken?"

That is **Health, Notices & Hardware Checks** — like taking a system to a clinic for a checkup, instead of waiting for it to collapse.

## Our central example: Maya's Monday morning checkup

Maya still has `front_door` and `backyard` from [FrigateConfig & CameraConfig](01_frigateconfig___cameraconfig_.md). As an `admin` from [Auth, Roles & Per-Camera Access](02_auth__roles___per_camera_access_.md), she opens **System → Health** on Monday morning and finds:

| Where it shows up | What Maya sees |
|---|---|
| Notices | "Backyard disconnected 47 times overnight" |
| Notices | A config warning she also saw in a settings form |
| Notices | "Front door input 1: audio codec will be transcoded for recording" |
| Hardware | Detector present, inference 18 ms — ok |
| Hardware | Face recognition fell back to CPU — warning |
| Hardware | Backyard connection: poor, 4.1 / 5 fps, 12 reconnects |

Three different kinds of problems, plus a separate hardware report card — all on one page, sorted so the scariest thing is first. She can acknowledge the overnight notice ("I saw it, tell me if it happens again"), mute a noisy warning for good, and click a row to jump straight to the setting that fixes it.

Without this page, each problem would live in a different place: a log file, a settings form, a camera wizard, a stats graph. Maya would have to go hunting. Health brings the clinics together.

## Key ideas in plain English

### 1. Three clinics, one waiting room

Think of a hospital with three clinics feeding one triage desk:

1. **Registry notices** — the backend remembers things that happened over time.
2. **Config checks** — the browser re-checks your settings against the same rules the settings forms use.
3. **Stream checks** — the browser probes every camera stream with `ffprobe` and reuses the camera wizard's rules.

```mermaid
flowchart TD
  R["Registry notices<br/>backend remembers"] --> H["HealthProblem rows"]
  C["Config checks<br/>browser reuses form rules"] --> H
  S["Stream checks<br/>ffprobe + wizard rules"] --> H
  H --> O["Sorted: severity, then source"]
  O --> P["Notices pane + status bar"]
```

All three clinics write the same kind of sticky note, defined in `web/src/types/health.ts` (simplified):

```ts
export type HealthProblem = {
  id: string; // "notice:12", "config:...", "stream:front_door:0:..."
  source: "registry" | "config" | "stream";
  severity: "error" | "warning" | "info";
  scope?: string; // camera chip, e.g. "front_door"
  text: string;
  link?: string; // settings page that fixes it
  onMute?: () => void;
};
```

That shared shape is the whole trick. The row component that draws the list never needs to know which clinic produced a row. It just shows a severity icon, an optional camera chip, the text, and buttons.

### 2. Clinic 1: Backend registry notices

Some problems only make sense over time. "Backyard disconnected once" is nothing; "47 times overnight" is a pattern. The backend keeps a **registry** — a notebook of notice *kinds* that have fired, with counts and timestamps:

```ts
export type Notice = {
  id: string; kind: string;
  severity: "error" | "warning" | "info";
  category: "camera" | "detector" | "model" | "system";
  scope: string | null; count: number;
  first_seen: number; last_seen: number;
  acknowledgeable: boolean;
  acknowledged_at: number | null; muted_at: number | null;
};
```

Each notice says *what kind* it is, *how many times* it happened, and *when* it was first and last seen. The human-readable sentence is filled in later from the kind plus its parameters.

These arrive the same way as everything else in [Real-Time WebSocket Feed](04_real_time_websocket_feed_.md): a REST snapshot first, then live WebSocket updates on top. A new overnight disconnect can appear on the Health page without a refresh.

### 3. Clinic 2: Browser config checks reuse the settings forms

Remember [Schema-Driven Configuration Forms](07_schema_driven_configuration_forms_.md)? Each settings section has **conditional messages** — warnings that appear only when a condition is true, like "this needs a restart" or "snapshots are on but recording is off."

Some of those messages are also flagged for Health. The flag is the only difference:

```ts
function healthMessages(section, level) {
  const config = getSectionConfig(section, level);
  const all = [...(config.messages ?? []), ...(config.fieldMessages ?? [])];
  return all.filter((m) => m.health); // only Health-flagged ones
}
```

`evaluateConfigHealth` in `web/src/utils/configHealth.ts` then walks every section, at global level and then per camera, building the same context object the forms use — full config, level, camera name, and that section's saved values — and keeps only messages whose condition is currently true.

Why reuse the rules instead of writing new Health-only checks? Because then the warning in the form and the warning on Health **can never disagree**. One rule, two places it can be shown.

One deduplication detail matters. Cameras inherit global values from Chapter 1, so a global problem would otherwise repeat once per camera. A helper, `inheritsGlobal`, checks whether a camera section still matches the global values it inherited. If it does, and the global row already fired, the per-camera copy is skipped. If a camera *overrides* the section, it keeps its own row, linking to that camera's settings page.

### 4. Clinic 3: Stream checks ffprobe every camera input

Config checks read YAML. Stream checks ask the cameras themselves. `useHealthChecks` in `web/src/hooks/use-health-checks.ts` sends each enabled camera to the backend's ffprobe endpoint — ffprobe is the tool that reports a stream's real codecs, resolution, and frame rate:

```ts
const res = await axios.get("ffprobe", {
  params: { paths: `camera:${name}`, detailed: true },
  timeout: 5000 + 12000 * inputs,
});
return { streams: res.data.map(ffprobeToTestResult) };
```

Cameras are probed two at a time, so one slow camera does not block the rest, and each input gets a generous timeout because the backend retries once. While a run is in progress, rows can show a spinner (`pending`) instead of a severity icon.

Then `streamHealth` in `web/src/utils/streamHealth.ts` turns probe results into rows, reusing the exact issue rules from the Add Camera wizard via `getStreamIssues`. A few wizard-only rules are filtered out, because they do not belong on Health:

```ts
getStreamIssues({ url, roles, brand, testResult: result }, t)
  .filter((issue) => issue.type !== "good"
    && !WIZARD_ONLY_RULES.has(issue.rule)
    && (issue.rule !== "audio-codec-record" || copiesAudio))
```

Two filters are worth understanding:

- **Audio codec for recording** only matters if the record preset actually copies audio through. The default preset transcodes to AAC, so a non-AAC source is fine there.
- **Unknown resolution** is skipped if Maya already set the resolution in config, or it came from a default — a set value needs no probe, and a failed startup probe has its own row.

If an input is restreamed through go2rtc, the fix link points at the go2rtc streams settings instead of the camera page, because that is where the problem actually lives. The result also counts how many cameras were checked and how many were clean — that summary feeds the Camera Streams card in the hardware pane.

### 5. Acknowledge vs. mute: "hide for now" vs. "hide for good"

Not every row deserves the same response. Health offers two ways to hide one:

| Action | Meaning | Comes back when |
|---|---|---|
| **Acknowledge** | "I saw it" | The notice happens again (only for repeatable kinds) |
| **Mute** | "Stop telling me" | Never, until you unhide it |

Registry notices support both, stored on the backend. Browser-built config and stream checks support **mute only** — they are recomputed on every load, so acknowledging them would be meaningless. Muting one stores its row id, like `stream:front_door:0:audio-codec-record`, in a muted-checks list on the backend.

Hidden rows are not deleted. Turn on "show hidden" and they appear in a separate drawer, most recently hidden first, with a line like "Muted at Jan 5, 9:41 AM" and an unhide button. The Notices pane also has severity filter checkboxes, so Maya can hide all `info` rows and see only errors and warnings.

### 6. Hardware rows: a separate report card

Notices answer "what needs attention?" Hardware rows answer a different question: "what is actually plugged in, and how fast is it running?"

`useHardwareHealth` combines three sources: the config from Chapter 1, two backend probes (`hardware/probe` for detectors present, `hardware/hwaccel` for acceleration presets available), and live stats from Chapter 4.

```ts
const { data: hardware } = useSWR("hardware/probe");
const { data: hwaccel } = useSWR("hardware/hwaccel");
const stats = useAutoFrigateStats(); // snapshot + WebSocket, Ch. 4
```

Each row has a state — `ok`, `warning`, `error`, or `unknown` — a label, a muted detail line saying what is actually running, and an optional colored message line explaining a problem. There are four groups:

```mermaid
flowchart TD
  A["hardware/probe + hwaccel"] --> D["Detector rows"]
  B["Live stats"] --> D
  B --> E["Enrichment + connection rows"]
  C["Config presets"] --> F["Hwaccel rows"]
  D --> P["HardwarePane cards"]
  E --> P
  F --> P
```

- **Object detection** — one row per model: is the configured device present, is its runner alive in stats, and how slow is inference?
- **Hardware acceleration** — one row per distinct `hwaccel_args` preset in use: is it a known preset family, and does the matching hardware exist?
- **Enrichments** — semantic search, face recognition, license plates, audio transcription: did each one get its accelerator, or quietly fall back to CPU?
- **Camera connections** — only cameras whose connection quality is *not* excellent, with fps vs. expected fps, reconnects, and stalls in the last hour. If none qualify, a green check says all cameras are excellent.

A **Recheck** button re-runs the hardware probe, and the Camera Streams card has its own run-again button for stream checks. Both reuse the same `useHealthChecks` store, which lives outside React so results survive switching between the Health tab's panes.

## What happens step-by-step

```mermaid
sequenceDiagram
  participant M as Maya
  participant H as Health tab
  participant B as Backend
  participant W as Browser checks
  M->>H: open System > Health
  H->>B: GET notices + hardware probes
  H->>W: evaluate config + ffprobe streams
  W-->>H: unified HealthProblem rows
```

1. Maya opens Health. The page fetches the config, registry notices, muted checks, and the hardware probes.
2. `useHealthProblems` converts each registry notice into a `HealthProblem` row, filling in its text from the notice kind and parameters — including a friendly "first seen / last seen, 47 times" line.
3. In the browser, `evaluateConfigHealth` runs the settings forms' own Health-flagged rules against the saved config, and `streamHealth` runs the wizard's rules against fresh ffprobe results.
4. All rows are merged, muted checks are filtered out, and `sortHealthProblems` orders them: severity first (errors before warnings before info), then by source.
5. Separately, `useHardwareHealth` builds the hardware cards from probe results plus live stats. Maya acknowledges the overnight disconnect notice, mutes the noisy stream warning, and clicks the face-recognition row's message to understand the CPU fallback.

## Deeper look at the real files

### `web/src/hooks/use-health-problems.ts` — the merger

This hook is the conductor for the Notices pane *and* the status bar, so both always agree. Registry notices get acknowledge and mute callbacks that call the backend; browser checks get only a mute callback that posts the row id to `notices/mute`. One subtlety: notice parameters are passed through i18next's `replace` option, keeping backend values out of i18next's own option names — a small guard against a parameter accidentally being treated as a translation setting.

### `web/src/utils/health.ts` — detector rows that avoid false alarms

`detectionRows` is careful in three places where a naive check would cry wolf:

- **Presence is three-valued**, not yes/no. `devicePresence` returns `present`, `unverified`, or `absent`. CPU is always present. Detectors the probe does not enumerate are unverified. A bare `onnx` or `openvino` with no accelerator attached is unverified, because those fall back to CPU legitimately. Only a *specific* probed device that is missing — like `edgetpu:0` with no Coral found — counts as absent.
- **Runner names must match the backend exactly.** `runnerNames` rebuilds them the way the backend does: the first use of a device keeps its raw name, repeats get `#2`, `#3` suffixes. Without that, a second model on the same device would look "not running."
- **Startup is not an error.** For the first 120 seconds after startup (`STARTUP_WINDOW_S`), stats-based rules report `unknown` instead of alarming Maya while detectors are still loading.

Only then do the runtime rules fire: a runner missing from stats is an error, and the slowest runner's inference speed crossing the warning or error threshold (the same thresholds the stats charts draw) produces a warning or error row.

### Hwaccel rows — presets, grouped by value

`hwaccelRows` groups cameras by their actual `hwaccel_args` value — camera-level plus any per-input overrides — so five cameras on one preset produce one row, not five. `hwaccelFamily` classifies each value:

```ts
if (value === "" || value === "auto") return { kind: "none" };
const match = PRESET_FAMILIES.find(([p]) => value.startsWith(p));
return match ? { kind: "preset", family: match[1] } : { kind: "custom" };
```

An unresolved `auto` means no hardware decoding for that input. A preset like `preset-nvidia` names a family. Anything else is custom args, reported as `unknown` — Frigate will not pretend to verify arguments it did not choose. If no preset is configured but the probe recommends one, the row is a warning suggesting it. If a preset's family is not in the probe's available list, that is a warning, not an error, because the resolved config and the device probe come from different sources and legitimately disagree on whole platform families. Healthy rows show live decoder usage from GPU stats when available.

### Enrichment rows — did it get its accelerator?

`enrichmentRows` only includes enrichments that are enabled. Remote providers and explicit CPU requests are fine by definition. For everything else, `acceleratorKeysFor` translates the requested device into probe keys that would satisfy it:

```ts
if (upper === "AUTO") return ANY_ACCELERATOR;
if (upper === "GPU") return ["openvino:GPU", "onnx:nvidia", "onnx:amd"];
if (upper.startsWith("CUDA")) return ["onnx:nvidia"];
```

Then three questions, in order: Did an explicit request fail to find its hardware (error)? Is the runtime device reported in stats an accelerator (proof enough, row is ok)? Or did it fall back to CPU despite an accelerator being present — an error if the device was explicitly requested, a warning if it is merely slow, and perfectly fine if the CPU is keeping up. Implicit defaults like face recognition's `GPU` accept *any* accelerator; only explicit overrides must match their own hardware.

### `web/src/components/health/NoticesPane.tsx` and `HardwarePane.tsx` — the two panes

`NoticesPane` renders the merged, sorted, severity-filtered rows, an empty-state green check when there are no problems at all, and the hidden drawer with a confirm dialog before "show all" unhides everything. `HardwarePane` renders the five cards — Object Detection, Hardware Acceleration, Enrichments, Camera Streams, Camera Connections — each row a small status icon, label, detail, and optional message. The streams card reuses `streamHealth`'s checked/clean counts, so the summary and the notice rows are computed from the same run and can never disagree.

## Summary

- Health merges **three clinics** into one list of unified `HealthProblem` rows: backend **registry notices** (REST snapshot plus WebSocket, with counts and first/last seen), browser **config checks** (the settings forms' own conditional messages, flagged for Health, deduplicated when cameras merely inherit a global problem), and **stream checks** (ffprobe of every enabled camera input, judged by the camera wizard's rules with Health-specific filters).
- Rows are **sorted by severity, then source**, and carry a scope chip, a fix link, and callbacks. **Acknowledge** hides a repeatable notice until it happens again; **mute** hides a row for good; hidden rows live in a drawer and can be brought back.
- **Hardware rows** are a separate report card: detector presence (present / unverified / absent, with a 120-second startup grace period) and inference speed, hardware-acceleration presets grouped by value, enrichment accelerators with CPU-fallback detection, camera stream check summaries, and per-camera connection quality.

Maya's Monday checkup now takes one glance instead of five investigations — and every warning she sees is either the backend remembering, a settings rule she already knows, or a camera answering for itself. That completes the tour: from the config blueprint in Chapter 1 to watching over the whole system's health here in Chapter 10.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
# Chapter 4: Real-Time WebSocket Feed

Welcome back! In [Browser Persistence & Overlay State](03_browser_persistence___overlay_state_.md), we learned how the app remembers *your* choices in a notebook in the browser.

Now we ask the opposite question:

> "How does the app learn about things that just happened, without you refreshing the page?"

That is the **Real-Time WebSocket Feed** — like a live news ticker running alongside the app.

## Our central example: Maya watching live

Maya is watching her two cameras from [FrigateConfig & CameraConfig](01_frigateconfig___cameraconfig_.md): `front_door` and `backyard`.

While she watches:

1. A person walks up to `front_door`.
2. A dog barks in the `backyard`.
3. The `backyard` camera suddenly goes offline.
4. A background job finishes re-indexing thumbnails.

If the app only asked the server once when the page loaded, Maya would see none of this until she pressed refresh. She would have to refresh every few seconds and hope she caught things in time.

With a WebSocket feed, the server can *push* tiny messages to the browser the moment something happens:

> "Hey! New person on `front_door`!" — the badge appears instantly, no refresh.

This chapter is about that ticker tape. It is **not** the video itself — the video stream is next chapter, [Live Streaming Stack & Governors](05_live_streaming_stack___governors_.md). This ticker carries small JSON facts *about* the video: who appeared, is motion on, is a camera offline, did a job finish.

## Key ideas in plain English

### 1. Snapshot first, ticker second

Think of opening a newspaper:

- **REST/SWR is the printed snapshot.** When a page opens, it fetches the current state once. This is the same SWR idea from Chapter 1, where we fetched `"config"` once.
- **WebSocket is the live ticker.** After that first photo, small updates stream in and replace pieces of it.

You almost always need both. The snapshot answers "what is true right now?" The ticker answers "what just changed?"

```ts
// REST/SWR: the starting photo
const { data: initial } = useSWR("stats");

// WebSocket: the live ticker after that
const latest = useFrigateStats();
const stats = latest ?? initial;
```

If a live message has arrived, use it. Otherwise fall back to the snapshot. That one line is the pattern used all over the app.

### 2. One connection, many topics

A WebSocket is one open phone line. To keep messages organized, each message has a **topic** — like a TV channel name.

| Kind | Example topics | What it tells you |
|---|---|---|
| System | `stats`, `model_state`, `job_state` | CPU, detectors, offline cameras, running jobs |
| Events | `events`, `reviews`, `triggers` | A person/car appeared, updated, or ended |
| Tracked objects | `tracked_object_update` | A face name, license plate, or description was learned |
| Per-camera | `front_door/motion`, `backyard/enabled` | Motion on/off, camera enabled, audio level, zones |

Per-camera topics always start with the camera name. That prefix is very useful, as we will see in Key Idea 4.

```mermaid
flowchart TD
  BE["Backend publishes"] --> WS["One WebSocket"]
  WS --> S["stats / jobs / model"]
  WS --> E["events / reviews"]
  WS --> C["front_door/motion<br/>backyard/enabled"]
  S --> UI["Pages update live"]
  E --> UI
  C --> UI
```

One connection carries all of these. Each page just listens for the topics it cares about.

### 3. Every message has a topic and a payload

A message is like an envelope:

```ts
{
  topic: "events",
  payload: { type: "new", after: { camera: "front_door", label: "person" } },
  timestamp: 1718000000000
}
```

The **topic** says what kind of news this is. The **payload** is the details inside. Sometimes the payload arrives as a ready-made object, sometimes as a JSON string that still needs parsing — the helper code handles both the same way everywhere.

The shapes of payloads are described in `web/src/types/ws.ts`. For example, an event is always a before/after pair:

```ts
export interface FrigateEvent {
  type: "new" | "update" | "end";
  before: FrigateObjectState;
  after: FrigateObjectState;
  // after.camera tells us which camera
}
```

`new` means it just appeared, `update` means it changed, `end` means it left. Reviews look similar, with types `"new" | "update" | "end" | "genai"`.

A whole camera snapshot looks like this, simplified:

```ts
export interface FrigateCameraState {
  config: { enabled: boolean; detect: boolean };
  motion: boolean;
  objects: ObjectType[];
  audio_detections: AudioDetection[];
}
```

That is the starting photo for one camera: is it on, is there motion, who is being tracked right now.

### 4. "Which camera is this about?" — `extractCameraName`

Many pages need to filter: "Show me only `front_door` news." But messages store the camera in two different places.

First, in the topic itself: `backyard/motion` clearly means backyard.

```ts
const parts = message.topic.split("/");
if (parts.length >= 2 && !EVENT_TOPICS.has(message.topic)) {
  return parts[0]; // "backyard/motion" -> "backyard"
}
```

Second, inside the payload, for topics like `events` that are shared across all cameras:

```ts
const data = typeof message.payload === "string"
  ? JSON.parse(message.payload)
  : message.payload;
if ("camera" in data) return data.camera;
if (data.after?.camera) return data.after.camera;
```

The helper `extractCameraName` in `web/src/utils/wsUtil.ts` tries both places, and returns `null` for pure system messages like `stats` that belong to no camera. It knows to skip known non-camera topics first:

```ts
const EVENT_TOPICS = new Set([
  "events", "reviews",
  "tracked_object_update", "triggers",
]);
const SYSTEM_TOPICS = new Set([
  "stats", "model_state", "job_state",
  // ...plus a few more system topics
]);
```

Without this helper, every filter in the app would have to re-invent the same guessing logic — and get it wrong in slightly different ways.

### 5. `useCameraActivity`: snapshot + ticker = current list

This is the heart of the Live page. Maya opens `front_door`. The hook `useCameraActivity` in `web/src/hooks/use-camera-activity.ts` maintains one list: "objects being tracked right now."

It works in two steps:

1. **Start from the snapshot.** `useInitialCameraState` asks the backend for the current camera state.
2. **Apply every event on top.** `useFrigateEvents` streams `new` / `update` / `end` events, and each one patches the list.

```ts
const { payload: snapshot } =
  useInitialCameraState(camera?.name ?? "");
useEffect(() => {
  if (snapshot) setObjects(snapshot.objects ?? []);
}, [snapshot]);
```

Then events keep that list honest:

```ts
if (updatedEvent.after.camera !== camera.name) return;
if (updatedEvent.type === "end") {
  // remove that object from the list
  newObjects.splice(index, 1);
  return newObjects;
}
```

Events for the *other* camera are ignored. An `end` event removes the object. A `new` event adds it — unless it is stationary, because a parked car sitting still forever should not light up the "active tracking" badge:

```ts
if (index === -1 && !after.stationary) {
  return [...existing, newObject];
}
// stationary objects are ignored on purpose
```

The same hook also listens to smaller per-camera topics:

```ts
const { payload: cameraEnabled } =
  useEnabledState(camera?.name ?? "");
const { payload: detectingMotion } =
  useMotionActivity(camera?.name ?? "");
```

Plus audio detections. If the camera is disabled, the hook politely returns empty lists — no badges for a camera that is switched off.

```mermaid
flowchart LR
  A["1 Snapshot<br/>objects = []"] --> B["2 new person"]
  B --> C["objects = [person]"]
  C --> D["3 end person"]
  D --> E["objects = []"]
```

### 6. A message buffer for the log viewer: pause, filter, batch

Sometimes Maya wants to see the ticker itself, raw — for debugging. That is the WebSocket log viewer in the Logs page, powered by `useWsMessageBuffer` in `web/src/hooks/use-ws-message-buffer.ts`.

It has three friendly superpowers:

- **Pause:** while paused, new messages are dropped, not queued. The view freezes so Maya can read.
- **Filter:** keep only messages for chosen cameras (using `extractCameraName` from Key Idea 4), or only chosen topic categories.
- **Batching (backpressure):** if 200 messages arrive in one second, re-rendering 200 times would freeze the browser. Instead, messages pile into a buffer and the screen updates at most every 200 ms.

```ts
setInterval(() => {
  if (dirtyRef.current) {
    dirtyRef.current = false;
    setVersion(v => v + 1); // re-render once
  }
}, 200); // at most 5 times per second
```

And the buffer is capped, so old messages fall off the front instead of growing forever:

```ts
if (pausedRef.current) return;
if (!shouldIncludeMessage(msg)) return;
buf.push(msg);
if (buf.length > maxSize) {
  buf.splice(0, buf.length - maxSize);
}
```

Default cap is 2000 messages. Think of it as a conveyor belt with a fixed length: new boxes push the oldest ones off the end.

## What happens step-by-step

```mermaid
sequenceDiagram
    participant Maya
    participant App
    participant API as Backend API
    participant WS as WebSocket
    Maya->>App: open Live
    App->>API: GET initial snapshot
    WS-->>App: events: new person
    App-->>Maya: person badge appears
```

1. Maya opens Live for `front_door`. The app fetches the initial camera snapshot via SWR: no objects, no motion.
2. The app subscribes to the WebSocket feed. From now on, the backend pushes news instead of Maya polling.
3. A person walks in. The backend publishes an `events` message with `type: "new"` and `after.camera: "front_door"`.
4. `useCameraActivity` adds that person to its list. The Live page shows a "person" badge instantly.
5. Motion flips on via `front_door/motion`, and a `stats` message arrives saying `camera_fps` for `backyard` dropped to 0 — so the backyard card can show "offline" without a refresh.
6. The person leaves. An `end` event arrives, the object is removed from the list, and the badge disappears.

## Deeper look at the real files

### `web/src/types/ws.ts` — the dictionary of payload shapes

Beyond events and camera state, this file defines the other payloads you will meet:

- `TrackedObjectUpdateReturnType` — a face name, plate, description, or transcription learned about an existing object. Its `type` is one of `"description" | "lpr" | "transcription" | "face"`.
- `Job` — a background job with `status` like `"running"` or `"success"`, plus start/end times and errors.
- `ModelState` — whether the AI model is `"downloading"`, `"training"`, `"complete"`, and so on.

These are TypeScript *descriptions* only, like the config mirror from Chapter 1. They help the editor autocomplete, but the real messages come from the backend at runtime.

### `web/src/hooks/use-stats.ts` — snapshot + live, and jobs

The `useAutoFrigateStats` hook is Key Idea 1 in real code: SWR snapshot first, WebSocket `stats` wins when it arrives. The System page then turns those live stats into friendly warnings — camera offline, slow detector, skipped detections — without anyone refreshing.

Jobs use the same pattern. To check whether a debug replay is running:

```ts
const { payload: replayJob } =
  useJobStatus("debug_replay", isAdmin);
const replayActive =
  replayJob?.status === "running";
```

Note `isAdmin` is passed in: non-admins (Leo and Sam from [Auth, Roles & Per-Camera Access](02_auth__roles___per_camera_access_.md)) never even ask for that snapshot.

### `web/src/hooks/use-camera-activity.ts` — careful merging

Two details are worth noticing. First, all list updates use the *functional* form of the setter — "update based on the true current list" — so two events arriving close together cannot overwrite each other with stale copies.

Second, labels get smarter: if an event has a `sub_label` that matches a known attribute (like a verified face name), the badge shows that instead of the generic label. And `isCameraOffline` is a tiny pure helper: camera fps is 0 *and* the service has been up for over a minute (so a just-started system does not flash "offline" during boot).

### `web/src/hooks/use-ws-message-buffer.ts` — the conveyor belt

The hook subscribes once via `useWsMessageSubscribe`, then applies pause and camera filtering before anything enters the buffer. A `dirtyRef` flag remembers "something arrived since the last render," and the 200 ms timer turns that flag into a single re-render. The returned `messages` array is a fresh copy each time the version changes, so downstream components reliably notice the update.

### `web/src/components/ws/WsMessageFeed.tsx` and `WsMessageRow.tsx` — showing the ticker

`WsMessageFeed` is the viewer shell: Pause/Resume and Clear buttons, a message count, topic-category filters, camera filters, and auto-scroll that only sticks to the bottom if Maya is already near the bottom.

```ts
const { messages, clear } = useWsMessageBuffer(
  maxSize, paused,
  { cameraFilter: selectedCameras },
);
```

Topic filters group raw topics into friendly categories — Events, Reviews, Classification, Face Recognition, LPR, Camera Activity, System. A `tracked_object_update` about a face counts as "Face Recognition," while one about a description counts as "Events." Camera filters come from the config in Chapter 1, with replay cameras hidden.

Each row, `WsMessageRow`, is a compact summary line: timestamp, color-coded topic badge (blue for events, green for camera activity, purple for system), a type badge (`new`/`update`/`end`, or `face`/`lpr`/`description` in their own colors), the camera name from `extractCameraName`, and a one-line summary like `label: person`. Clicking a row expands it to pretty-printed, syntax-highlighted JSON with a Copy button.

## Summary

- WebSockets are the live news ticker; REST/SWR provides the initial snapshot. Pages typically use the live value when present and fall back to the snapshot.
- One connection carries many topics: system (`stats`, `job_state`, `model_state`), events (`events`, `reviews`), tracked-object updates (face, plate, description), and per-camera topics like `{camera}/motion` and `{camera}/enabled`.
- `extractCameraName` in `wsUtil.ts` finds the camera from the topic prefix or from the payload (`camera`, `after.camera`, `before.camera`), which makes filtering consistent everywhere.
- `useCameraActivity` merges an initial camera snapshot with streamed events — adding on `new`, patching on `update`, removing on `end` — plus motion, enabled, and audio state, to maintain the current object list.
- `useWsMessageBuffer` powers the log viewer with pausing, camera/topic filtering, a capped buffer, and 200 ms batching so a flood of messages cannot freeze the browser.

Maya now sees people, motion, audio, and offline warnings the moment they happen — no refreshing. Next, in [Live Streaming Stack & Governors](05_live_streaming_stack___governors_.md), we will look at the harder live problem: moving the actual video frames, and keeping many camera players from overwhelming the browser.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
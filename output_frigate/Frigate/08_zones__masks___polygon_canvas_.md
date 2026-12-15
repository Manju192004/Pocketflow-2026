# Chapter 8: Zones, Masks & Polygon Canvas

Welcome back! In [Schema-Driven Configuration Forms](07_schema_driven_configuration_forms_.md), we learned how most settings pages are auto-generated from the blueprint in [FrigateConfig & CameraConfig](01_frigateconfig___cameraconfig_.md).

But one setting cannot be a dropdown or a slider:

> "Alert me only when a person is *in the driveway* — not on the sidewalk."

That needs drawing. That is **Zones, Masks & Polygon Canvas** — like chalk outlines on a floor plan, or tracing paper laid over a camera photo.

## Our central example: Maya draws three outlines

Maya still has `front_door` and `backyard`. As an `admin` from [Auth, Roles & Per-Camera Access](02_auth__roles___per_camera_access_.md), she opens the Masks & Zones settings and draws three different outlines:

| Outline | Where | Job in plain English |
|---|---|---|
| **zone** `driveway` | `front_door` | Only alert for a person/car *inside* this shape |
| **motion_mask** `tree` | `backyard` | *Ignore motion* inside — swaying branches are not visitors |
| **object_mask** `street` | `front_door` | *Ignore objects* inside — the neighbor's porch across the street |

All three look the same on screen: a coloured polygon with draggable corners. The difference is what Frigate does with objects inside the shape.

Without this canvas, Maya would have to guess magic numbers like `0.08,0.55,0.42,0.48...` in YAML and hope she pictured the camera correctly. With it, she clicks where she means.

## Key ideas in plain English

### 1. Points are stored normalized: 0 to 1, not pixels

A camera image is a rectangle. Imagine marking it with percentages:

- `0, 0` = top-left corner
- `1, 0` = top-right corner
- `0, 1` = bottom-left corner
- `0.5, 0.5` = dead centre

A driveway zone might be stored in YAML as one string:

```text
0.08,0.55, 0.42,0.48, 0.55,0.78, 0.12,0.95
```

That is just four corners written flat: `x,y, x,y, x,y, x,y`. Because these numbers are *relative*, the same zone works whether the canvas is shown at 1000px wide on a monitor or 400px wide on a phone.

### 2. One shape type, three jobs

In `web/src/types/canvas.ts`, every outline is the same object (trimmed):

```ts
export type PolygonType = "zone" | "motion_mask" | "object_mask";
export type Polygon = {
  camera: string; name: string; type: PolygonType;
  points: number[][]; isFinished: boolean;
  color: number[]; objects: string[]; enabled?: boolean;
};
```

The `type` field is the job label. `points` are the corners. `isFinished` means "Maya closed the loop." `color` paints it. `objects` matters for zones and object masks — *which* labels count here, like `person` or `car`.

Think cookie cutters: same cutter shape, three different doughs.

### 3. A Konva canvas laid over the latest frame

The drawing surface is `PolygonCanvas` in `web/src/components/settings/PolygonCanvas.tsx`. It first fetches a fresh still photo:

```ts
const img = new window.Image();
img.src = `${apiHost}api/${camera}/latest.webp?cache=${Date.now()}`;
```

`Date.now()` is a cache-buster — "give me the newest frame, not a copy from an hour ago."

Then it draws with **Konva**, a drawing library. Think of it as stacked tracing sheets:

```tsx
<Stage width={width} height={height} onMouseDown={handleMouseDown}>
  <Layer>
    <Image image={image} width={width} height={height} />
    {/* polygons drawn on top of the photo */}
  </Layer>
</Stage>
```

The `Stage` is the whole board, the `Layer` is one sheet, the photo is the bottom sheet, and the chalk outlines go on top. The active polygon is drawn last, so its handles are never hidden underneath others.

### 4. Drawing: click to add, drag to move, click the first point to finish

Each polygon is rendered by `PolygonDrawer`. Its corners are small white circles:

```tsx
{points.map((point, i) => (
  <Circle key={i} x={point[0]} y={point[1]}
    radius={6} draggable={isActive}
    onDragMove={handlePointDragMove} />
))}
```

Only the *active* polygon shows draggable corners. The interaction rules are friendly:

- **Click** on the image: add a new corner. The code tries to insert it on the edge you clicked, so points stay in order around the shape.
- **Drag a corner**: move just that point, clamped inside the image so you cannot lose it off-screen.
- **Drag the shape itself** (when finished): move the whole polygon. A bound function keeps every corner inside the frame.
- **Click the first corner** (`point-0`, which grows bigger on hover) after at least 3 points: close the loop. `isFinished` becomes `true`.
- **Right-click a corner**: delete that point. **Cancel** in the edit pane discards your edits entirely.

Finished polygons also show little distance labels at the midpoint of each edge — helpful when Maya wants the driveway shape to roughly match real-world distances.

### 5. Snap: corners stick to nearby edges like magnets

Maya often wants a new zone corner to line up exactly with an existing mask edge. If `snapPoints` is on, a helper checks nearby finished polygons:

```ts
const snapped = snapPointToLines(newPoint, otherPolygons, 10);
if (snapped) newPoint = snapped; // within 10px? stick to the edge
```

Under the hood, `snapPointToLine` in `canvasUtil.ts` projects your click onto each nearby line segment. If the projected spot is within the threshold, you get that spot instead of your raw click. It only snaps to *other, finished* polygons — never to the shape you are currently drawing, which would cause weird jumps.

### 6. Saving: pixels back to a 0-to-1 string

Drawing happens in pixels because that is what the screen shows. Saving must convert back. The same scaling helper works both ways:

```ts
const normalized = interpolatePoints(
  polygon.points, scaledWidth, scaledHeight, 1, 1);
const coordinates = flattenPoints(normalized).join(",");
```

`interpolatePoints` divides each pixel by the canvas size (and rounds to 3 decimals). `flattenPoints` turns `[[0.1,0.2],[0.9,0.2]]` into `[0.1,0.2,0.9,0.2]`. Joining with commas gives the YAML string from Key Idea 1. That string is sent to the backend with `PUT config/set`, plus an `update_topic` like `config/cameras/front_door/zones` so only the relevant process reloads.

Loading is the mirror image, in `parseCoordinates`:

```ts
function parseCoordinates(s: string) {
  const parts = s.split(",");
  const points = [];
  for (let i = 0; i < parts.length; i += 2) {
    points.push([parseFloat(parts[i]), parseFloat(parts[i + 1])]);
  }
  return points; // [[0.08, 0.55], [0.42, 0.48], ...]
}
```

Split, then take two numbers at a time as `x,y` pairs. Then multiply by the canvas width/height to draw.

```mermaid
flowchart LR
  A["YAML string<br/>0.1,0.2,..."] --> B["parseCoordinates"]
  B --> C["0..1 points"]
  C --> D["scale to pixels"]
  D --> E["Konva canvas"]
```

### 7. The side list: toggle, copy, delete

Next to the canvas, `PolygonItem` lists every outline for the camera. Hovering a row highlights that polygon on the canvas, and vice versa. Clicking its icon toggles it live on/off via WebSocket (`ON` / `OFF`) — no save needed for a temporary toggle, just like the per-camera topics in [Real-Time WebSocket Feed](04_real_time_websocket_feed_.md).

A hook, `usePolygonStates`, keeps the canvas colours in sync with those live toggles:

```ts
const topic = polygon.type === "zone"
  ? `${camera}/zone/${name}/state`
  : `${camera}/motion_mask/${name}/state`;
const enabled = wsValue === "ON" ? true
  : wsValue === "OFF" ? false : (polygon.enabled ?? true);
```

Live WebSocket state wins; otherwise fall back to the saved `enabled` flag in config. Disabled polygons are drawn desaturated and dashed so Maya can tell at a glance.

### 8. Renaming a zone is a search-and-replace everywhere

Here is the trap. Other settings refer to a zone *by name*:

```yaml
review:
  alerts:
    required_zones: [driveway]   # only alert inside "driveway"
snapshots:
  required_zones: [driveway]
```

If Maya renames `driveway` to `yard` and only the zone itself changes, every `required_zones: [driveway]` now points at nothing — alerts silently break. Deleting has the same problem.

So a dedicated utility, `zoneReferenceUpdates` in `web/src/utils/zoneEdutUtil.ts`, computes *all* the follow-up edits before anything is saved. That is the next section's star.

## What happens step-by-step

```mermaid
sequenceDiagram
 participant M as Maya
 participant C as PolygonCanvas
 participant API as Backend
 M->>C: click points on latest frame
 C->>C: drag, snap, click point-0 to finish
 C->>API: PUT coordinates "0.1,0.2,..."
 API-->>M: saved + toast
```

1. Maya picks `front_door`, clicks **Add Zone**. A new, unfinished polygon becomes active and the cursor turns into a crosshair.
2. She clicks four corners of the driveway on the latest frame. She drags one corner, snaps another to the motion-mask edge, and clicks the first corner to finish.
3. The edit pane's Zod validation now passes — an unfinished polygon cannot be saved:

```ts
isFinished: z.boolean().refine(
  (val) => val === true,
  { message: "must finish polygon first" },
),
```

4. She presses Save. Points are scaled back to 0..1, flattened to a string, and sent to `config/set`.
5. The config cache refreshes (`updateConfig()`), the toast confirms success, and the new zone appears in the side list — ready to be named in `required_zones`.

## Deeper look at the real files

### `web/src/utils/canvasUtil.ts` — the pocket calculator

Small pure helpers, each doing one job: `getAveragePoint` (centre of points), `getDistance` (edge length label), `minMax` (bounding box, used to keep group-drag inside the frame), `masksAreIdentical` (did anything actually change?), and `toRGBColorString`, which turns a colour array into CSS:

```ts
return `rgba(${color[2]},${color[1]},${color[0]},${darkened ? "0.7" : "0.3"})`;
```

Note the reversed order — the stored array is not in CSS order. Disabled polygons get a desaturated version of the colour computed in `PolygonDrawer`, plus a dashed stroke.

### `PolygonCanvas.tsx` — adding points in the right order

When Maya clicks while drawing, `addPointToPolygon` does not just append. It checks which existing edge the click falls inside (a simple bounding-box test between consecutive corners) and inserts the new point there. That keeps the outline from tangling into a bow-tie. Clicking a *finished* polygon's edge (the invisible `unfilled-line` hit area) inserts a point the same way, so finished shapes stay editable.

Dragging a point goes through `handlePointDragMove`: snap if enabled, clamp to the stage, then replace that one point in the array. Whole-shape dragging ends in `handleGroupDragEnd`, which bakes the offset into every point and resets the group position to zero — the points themselves are the truth, the drag is temporary.

### The edit panes — same pattern, three flavours

`MotionMaskEditPane` and `ObjectMaskEditPane` (the zone pane follows the same pattern) each own a small form: friendly name, internal ID (checked unique with Zod), and an `enabled` switch. On save they build the identical shape:

```ts
const maskConfig = {
  friendly_name, enabled,
  coordinates, // the normalized string
};
```

Where the config lives depends on the type. A motion mask goes under `motion.mask`; an object mask is either global or tied to one object filter:

```ts
const section = globalMask
  ? { objects: { mask: { [maskId]: maskConfig } } }
  : { objects: { filters: { [label]: { mask: { [maskId]: maskConfig } } } } };
```

Renaming a mask is handled by deleting the old ID first, then writing the new one — otherwise you'd end up with two masks. The motion-mask pane adds one kindness: if the polygon covers 35% or more of the frame, it warns Maya, because masking most of the camera usually means detection is effectively off.

### `PolygonItem.tsx` — deleting safely

Delete shows a confirmation dialog, then builds one combined update. For a zone in base (non-profile) mode:

```ts
const references = zoneReferenceUpdates(cameraConfig, polygon.name);
needsRestart = Object.keys(references).length > 0;
cameraUpdate = { ...deleteSection, ...references };
```

If other settings referenced the zone, those processes only pick the change up on restart — so the UI shows "restart required" instead of pretending everything is live. Masks, by contrast, also get deleted from any profile that has its own override for them.

### `zoneEdutUtil.ts` — the reference rewriter

This is the utility from Key Idea 8. It knows every section whose `required_zones` list names zones:

```ts
const REQUIRED_ZONES_SECTIONS = [
  "review.alerts", "review.detections",
  "objects.genai", "snapshots",
  "mqtt", "onvif.autotracking",
];
```

For each section, if the list contains the old name, it rewrites the whole list — renamed, or with the zone dropped on delete — and de-duplicates it:

```ts
const renamed = zones.flatMap((z) =>
  z !== name ? [z] : newName ? [newName] : []);
put([...prefix, ...path, "required_zones"], [...new Set(renamed)]);
```

Two subtle details are worth noticing. Lists are written *whole* at camera level, so a list Maya inherited from the global config gets an explicit camera-level copy with the fix applied. And profile overrides are moved too:

```ts
put(["profiles", profile, "zones", name], null); // delete old
if (newName) put(["profiles", profile, "zones", newName], zone);
```

Writing `null` is how this config system says "remove this key." A small guard uses `setWith(..., Object)` when building paths, so a profile literally named `"123"` cannot accidentally become an array index. If the returned object is empty, nothing else referenced the zone — and no restart is needed.

```mermaid
flowchart TD
  A["Rename driveway to yard"] --> B["zoneReferenceUpdates"]
  B --> C["rewrite required_zones lists"]
  B --> D["move profile zone overrides"]
  C --> E["one PUT config/set"]
  D --> E
```

## Summary

- Zones, motion masks, and object masks are the same drawable polygon with three different jobs: alert only inside, ignore motion inside, or ignore objects inside.
- Points are stored normalized between 0 and 1 as a comma string. `parseCoordinates` turns the string into points; `interpolatePoints` + `flattenPoints` turn canvas pixels back into the string on save.
- `PolygonCanvas` draws a Konva `Stage`/`Layer` over the latest camera frame. `PolygonDrawer` renders the outline and draggable corners; users can add points, drag points or whole shapes, snap to nearby finished edges (10px), right-click to delete a point, and click the first point to finish.
- Edit panes validate with Zod (unique ID, finished polygon required) and save via `config/set` with a per-section update topic.
- The side list (`PolygonItem`) toggles polygons live over WebSocket, with `usePolygonStates` falling back to the saved `enabled` flag.
- Renaming or deleting a zone must rewrite every `required_zones` list and profile zone override that references it. `zoneReferenceUpdates` computes all of those edits in one pass, and the UI asks for a restart when any exist.

Maya's driveway now alerts, her backyard tree is ignored, and renaming the zone later will not silently break her alerts. Next, in [Profiles & Runtime Overrides](09_profiles___runtime_overrides_.md), we will see how those same polygons can be overridden per-profile — a "night mode" driveway, for example — without touching the base camera config.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
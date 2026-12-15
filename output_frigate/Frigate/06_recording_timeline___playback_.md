# Chapter 6: Recording Timeline & Playback

Welcome back! In [Live Streaming Stack & Governors](05_live_streaming_stack___governors_.md), Maya's live video learned to step down to a weaker stream when hotel Wi-Fi got shaky.

Now we leave live TV behind and ask a different question:

> "Something happened yesterday at 2:13pm. How do I find that exact moment, preview it quickly, and then watch it properly?"

That is **Recording Timeline & Playback** — like scrubbing a DVR timeline on a TV remote.

## Our central example: Maya hunts for a 2:13pm visitor

Maya still has `front_door` and `backyard` from [FrigateConfig & CameraConfig](01_frigateconfig___cameraconfig_.md).

Yesterday at about 2:13pm, a notification said a person was at `front_door`. Maya wants to know:

1. Was it a delivery driver or someone stranger?
2. What happened just before and after?
3. Can she save a short clip from 2:12pm to 2:15pm to share?

She opens the Review page. She does **not** browse a folder of thousands of tiny video files. Instead she sees:

- a list of review cards, grouped by severity
- a vertical timeline she can drag like a DVR scrub bar
- a tiny preview that plays when she hovers a card
- a full player when she clicks

That whole experience has to solve four problems at once: the timeline is huge, previews must be cheap, wall-clock time is not the same as video-player time, and full-quality playback may stall on a weak network.

## Key ideas in plain English

### 1. The Review page is a DVR guide, not a file folder

Frigate records video as many small segments over time. The Review page turns those segments into a friendly list of *review segments* — moments worth looking at.

Each segment has a severity:

| Severity | Plain meaning |
|---|---|
| `alert` | Something important, like a person where Maya cares |
| `detection` | A tracked object, but less urgent |
| `significant_motion` | Motion that passed Frigate's filters |

The page in `web/src/pages/Events.tsx` fetches those segments, groups them by severity, and also fetches summaries: how many events per day, and how much recording exists per hour. Cameras are filtered through `allowedCameras` from [Auth, Roles & Per-Camera Access](02_auth__roles___per_camera_access_.md), so Sam the dog-sitter would simply never see `front_door` cards.

Your personal choices from [Browser Persistence & Overlay State](03_browser_persistence___overlay_state_.md) also show up here: `showReviewed` remembers whether Maya hides already-reviewed cards, and `playbackRate` remembers her preferred speed.

### 2. Virtualized timeline: only draw what Maya can see

A whole day at fine detail is enormous. If every 8-pixel row for a week were drawn at once, the browser would freeze.

So the timeline uses a **virtualized list**. Think of a very long film strip, or a book with 10,000 pages: you only put the pages currently on the desk. As you scroll, old pages are recycled for new ones.

```mermaid
flowchart TD
  A["Whole day or week"] --> B["Slice into<br/>time segments"]
  B --> C["Render only visible<br/>8-pixel segments"]
  C --> D["Scroll reuses rows<br/>for new times"]
  D --> C
```

Each segment covers `segmentDuration` seconds — for example 60 seconds, 30 seconds, or 5 seconds. `MotionReviewTimeline` and `EventReviewTimeline` both build a list of segment start times, then hand that list to a virtualized component that only mounts the rows on screen.

In plain English: Maya can scrub a week, but the browser only ever holds a screenful of rows in memory.

### 3. One timeline, four handles: handlebar, zoom, minimap, export

The shared shell is `ReviewTimeline`. On top of the virtualized segments it can show several draggable tools:

- **Handlebar** — the red bar at the current time. Drag it and Maya scrubs. While dragging, the full player pauses and a lightweight preview follows her finger or mouse.
- **Zoom levels** — buttons to zoom in or out. Zooming in makes each segment cover fewer seconds, so rows get taller in *time detail*. Zooming out shows more time at once. The handlebar stays centered while zooming so Maya does not lose her place.
- **Minimap summary** — a tiny overview of the whole time range showing where busy periods are. Like the little map in the corner of a video game: "you are here, and the action is over there."
- **Export handles** — two blue handles marking a start and an end. The shaded middle is the clip Maya will export, for example 2:12pm to 2:15pm.

The same timeline can therefore be used for three jobs: finding a moment, watching a moment, and cutting a clip out of a moment.

The timeline also knows about gaps. Ranges with no recording, or with sub-stream-only recording, are passed in so Maya does not waste time scrubbing into empty space.

### 4. Hover preview: a cheap MP4, or cached frames for the current hour

Maya has 40 cards on screen. Playing full-quality video in all 40 would melt her laptop.

So hovering a card uses `PreviewPlayer`, which picks the cheapest thing that can answer "what is happening here?":

1. **If a preview MP4 exists for that hour**, play that. It is a small, muted, lightweight video file made just for previews.
2. **Else, if the time is the current or previous hour**, use cached preview frames. These are still images (`.webp`) saved while recording. Scrubbing just swaps the image to the nearest frame.
3. **Else**, show "no preview found" — honest, instead of a broken player.

This is why scrubbing feels instant: dragging the handlebar talks to the preview player, not to the heavy full player.

### 5. Click to watch: HLS playback and the wall-clock translator

Clicking a card opens the full recording view. Full playback uses **HLS**: the backend hands the browser one playlist that concatenates many recording segments into what looks like one long video.

Here is the catch. Maya thinks in wall-clock time — "2:13:05pm". The video player thinks in video time — "seconds since the start of this playlist". Those two clocks disagree for two sneaky reasons:

- **Trimmed first segment:** the HLS endpoint trims the first segment so the playlist starts exactly at the requested start time. Part of that first segment is cut off, so video time 0 is *not* the segment's original start.
- **Keyframe lead-in:** a video segment may include a few frames *before* its wall-clock start, because playback must begin at a keyframe. So a segment whose wall length is 5 seconds might have a playlist duration of 7 seconds. The extra 2 seconds are lead-in.

A translator is needed in both directions. That translator is `DynamicVideoController`, plus two helper functions in `web/src/utils/videoUtil.ts`. We will meet them in the deep dive, with a worked numeric example.

### 6. If full quality stalls, step down to the sub-stream

Full playback starts on the original (main) recording stream. On Maya's phone that may be too hungry.

`HlsVideoPlayer` reports signals — stalls started and ended, bandwidth samples, fatal network errors, fatal codec errors — to `AutoQualityGovernor`. The governor is a cousin of the live governor from [Live Streaming Stack & Governors](05_live_streaming_stack___governors_.md), but it watches different evidence: measured stall *time*, measured throughput, startup delay, and codec proof. When the evidence says "main cannot keep up", it downswitches to the sub-stream. If the connection later looks strong again, it can probe its way back up.

## What happens step-by-step

```mermaid
sequenceDiagram
    participant M as Maya
    participant R as Review page
    participant P as PreviewPlayer
    participant H as HLS player
    M->>R: drag handlebar to 14:13
    R->>P: scrubToTimestamp(14:13)
    P-->>M: preview MP4 or frames
    M->>H: click card, seek via controller
```

1. Maya opens Review. The page fetches review segments for the last 24 hours, summaries, and per-hour previews.
2. She drags the red handlebar down the timeline to roughly 2:13pm. The virtualized list renders only the visible rows around her finger.
3. The preview player follows the drag: an MP4 if one exists for that hour, otherwise cached frames if it is recent.
4. She hovers the "person at front_door" card. The lightweight preview plays muted. Yes — delivery driver.
5. She clicks. The recording view opens, `DynamicVideoController` translates "2:13:05pm" into playlist seconds, and the HLS player starts there.
6. Halfway through, the video stalls on her phone network. The governor downswitches to the sub-stream instead of freezing forever.
7. Later she drags the two blue export handles to 2:12–2:15pm and exports just that slice.

## Deeper look at the real files

### `web/src/pages/Events.tsx` — the conductor

This page owns the data. It fetches review segments with SWR (the caching library from Chapter 1), groups them by severity, and keeps the list fresh when the live ticker from [Real-Time WebSocket Feed](04_real_time_websocket_feed_.md) says a review ended:

```ts
switch (segment.severity) {
  case "alert": alerts.push(segment); break;
  case "detection": detections.push(segment); break;
  default: motion.push(segment);
}
```

That tiny switch is the whole grouping idea: one fetched list becomes three severity lists, and the tabs Maya clicks just pick one list. The page also fetches `review/summary` (refreshed every 30 seconds) and `recordings/summary`, and it asks `useCameraPreviews` for preview videos, refreshing when the hour rolls over. Clicking a card sets the `recording` overlay state from Chapter 3, which swaps the page to `RecordingView` without changing the URL.

### `ReviewTimeline.tsx`, `EventReviewTimeline.tsx`, `MotionReviewTimeline.tsx` — the DVR shell

The two timeline flavours share one shell. `EventReviewTimeline` colours segments by severity. `MotionReviewTimeline` colours by motion amount and can collapse to motion-only segments. Both build segment times like this:

```ts
const segmentCount = Math.ceil(duration / segmentDuration);
const segmentTimes = Array.from(
  { length: segmentCount },
  (_, i) => startAligned - i * segmentDuration,
);
```

Read it as: "start at the aligned top time, then step backwards one segment at a time." Those times are passed down to the virtualized list, which renders only the visible 8-pixel rows.

The shell, `ReviewTimeline`, adds the handles. Each handle — handlebar, export start, export end — is wired through the same `useDraggableElement` hook, which converts mouse or touch movement into a time aligned to a segment boundary:

```tsx
<ReviewTimeline
  showHandlebar={playing}
  handlebarTime={time}
  showExportHandles={exporting}
  onZoomChange={setZoomLevel}
  currentZoomLevel={zoomLevel}>
```

Notice the pattern: the parent owns the times (`handlebarTime`, export start/end) and the zoom level; the timeline just draws handles and reports drags back up. Zoom buttons clamp to the `possibleZoomLevels` list, and a `showMinimap` flag with minimap start/end times is passed through to the virtualized segments so the overview summary can be drawn from the same data.

One protective detail: export start and end are padded to segment boundaries, so Maya can never drag them into a zero-length or inverted export by accident.

### `web/src/components/player/PreviewPlayer.tsx` — cheap hover previews

The decision tree from Key Idea 4 is literally the first lines of this component:

```tsx
if (currentPreview) return <PreviewVideoPlayer />;
if (isCurrentOrPreviousHour(timeRange.before))
  return <PreviewFramesPlayer />;
return <div>No preview found</div>;
```

For the MP4 path, scrubbing is subtraction. A preview file covers, say, 2:00:00 to 3:00:00. To show 2:13:05, the controller sets the video to 13 minutes 5 seconds *into the preview file*:

```ts
const seekTime = Math.max(0, time - preview.start);
video.currentTime = seekTime;
```

That is the whole trick — preview time is just wall-clock time minus the preview's start. The controller also remembers a pending seek while a previous seek is still finishing, and only applies it if it differs by at least half a second (one second on mobile), so fast scrubbing does not thrash the video element.

For the frames path, there is no video at all. The component fetches the list of cached frame timestamps for the hour, then finds the first frame at or after the target time:

```ts
const frame = frameTimes.find(p => time <= p);
img.src = `preview_${camera}-${frame}.webp`;
```

Swapping an `<img>` source is far cheaper than seeking a video, which is why this works well for scrubbing the current hour before a preview MP4 has been generated.

One more kindness: when the preview source changes from one hour to the next, the old video frame is drawn onto a canvas and shown as a still image while the new file loads. Maya sees a frozen frame instead of a black flash.

### `web/src/utils/videoUtil.ts` and `DynamicVideoController.ts` — the wall-clock translator

Now the heart of full playback. Start with the trimmed first segment:

```ts
if (first.start_time < rangeStart &&
    first.end_time > rangeStart) {
  return rangeStart - first.start_time;
}
return 0;
```

In words: "If the first segment started before the requested range but ends after it, the playlist cut off its head. The cut-off amount is the offset, and every later seek must subtract it." Example: segment starts 13:59:52, range starts 14:00:00, offset is 8 seconds.

Next, the main translation. Walk the recording segments in order, adding up playlist durations, until you reach the segment containing the target timestamp:

```ts
const wallLength = seg.end_time - seg.start_time;
const leadIn = Math.max(0, seg.duration - wallLength);
if (seg.end_time < timestamp) {
  seekSeconds += seg.duration;
} else {
  seekSeconds += leadIn + (timestamp - seg.start_time);
}
```

Worked example. Segment A: wall 14:12:50–14:12:55, duration 5. Segment B: wall 14:12:55–14:13:00, but duration 7, so lead-in is 2. Target: 14:12:57.

- Segment A is fully before the target: add 5.
- Segment B contains the target: add lead-in 2, plus 2 seconds into the segment.
- Seek position: `5 + 2 + 2 = 9` seconds into the playlist (before subtracting any trimmed-head offset).

Segments with `duration === 0` are skipped clips with no playlist media; a seek inside one simply lands on the next clip that plays.

`DynamicVideoController` owns this translation for a playing session. When a new playback starts, it stores the recordings and computes the offset once:

```ts
newPlayback(p) {
  this.recordings = p.recordings;
  this.timeRange = p.timeRange;
  this.inpointOffset = calculateInpointOffset(
    p.timeRange.after, this.recordings[0]);
}
```

Seeking then becomes a three-step recipe — translate, check, set:

```ts
const seekSeconds = calculateSeekPosition(
  time, this.recordings, this.inpointOffset);
if (seekSeconds === undefined) {
  this.setNoRecording(true); return;
}
player.currentTime = seekSeconds;
```

If the timestamp is outside every recording, `calculateSeekPosition` returns `undefined` and the view shows "no recording" instead of seeking into the void. When Maya asks to play after seeking, the controller waits for the video element's `seeked` event before calling play — with a one-second fallback on iOS, where `seeked` may never fire while paused. If the browser blocks autoplay with sound, `playWithTemporaryMuteFallback` retries muted, the same trick you saw in spirit in Chapter 5.

The reverse trip matters too: the player reports playlist seconds, but the timeline handlebar needs wall-clock time. `getProgress` walks the same segments backwards, clamping lead-in frames to the segment start:

```ts
const leadIn = Math.max(0, seg.duration - wallLength);
return seg.start_time +
  Math.max(0, playerTime - totalTime - leadIn);
```

Same lead-in correction, opposite direction. That symmetry is what keeps the handlebar and the video in agreement.

Finally, scrubbing versus playing: `scrubToTimestamp` delegates to the preview controller and pauses the full player, even if no preview can render that range. That pause matters — a hidden full player left running would report stale times on release and bounce the handlebar back.

### `HlsVideoPlayer.tsx` and `AutoQualityGovernor.ts` — signals in, sub-stream out

`HlsVideoPlayer` wraps hls.js and forwards quality signals to the governor through callback props. The wiring is small:

```ts
hls.on(Hls.Events.FRAG_LOADED, () => {
  onBandwidthSample(hls.bandwidthEstimate,
    hls.levels?.[0]?.bitrate);
});
hls.on(Hls.Events.STALL_RESOLVED, onStallEnd);
```

Every loaded fragment reports a bandwidth estimate. A stall start (`BUFFER_STALLED_ERROR`, or the video element's waiting event) opens a stall episode; stall resolved, playing, or pausing closes it. Paused time is explicitly never counted as stall time.

The governor's policy is a handful of constants:

```ts
const SEEK_GRACE_MS = 2000;
const SINGLE_STALL_MS = 4000;
const CUMULATIVE_STALL_MS = 7000; // per 60s
const STARTUP_MS = 10000;
```

Read them as patience budgets. Stalls within 2 seconds of a seek are "graced" — expected on any network, because the seek target is rarely buffered — and get a much longer budget. A single ordinary stall of 4 seconds triggers a downswitch. So does 7 seconds of total stall inside a rolling 60-second window, which catches chronic short freezes. And a separate 10-second startup timer covers the blind spot before playback begins, when no stall episode can exist yet.

Stall episodes are measured in *time*, not counted as events, because hls.js reports each stall episode only once:

```ts
stallStarted() {
  if (this.openEpisode) return;
  const graced = Date.now() - this.lastSeekTs < SEEK_GRACE_MS;
  this.openEpisode = { start: Date.now(), graced };
}
```

Opening an episode arms a timer; if the stall outlasts its budget, the timer fires the downswitch mid-stall instead of waiting for the freeze to end.

Bandwidth gets a predictive path — downswitch *before* freezing:

```ts
if (estimateBps < levelBitrateBps * 1.1) {
  lowSamples++;
  if (lowSamples >= 3) triggerDownswitch("bandwidth");
} else lowSamples = 0;
```

Three consecutive fragment samples below 110% of the stream's bitrate means the connection cannot sustain main quality, so the governor steps down to sub early. Fatal network errors (hls.js exhausted its retries) downswitch too, unless the player would rather restart loading.

Codec failures are treated as proof, not evidence:

```ts
fatalCodecError() {
  this.mainUnplayable = true;
  return this.triggerDownswitch("codec");
}
```

If the browser cannot decode the main stream's codec, retrying it will never help, so main is marked unplayable for this camera and never probed again.

```mermaid
flowchart TD
  A["HLS signals:<br/>stall, bandwidth, startup"] --> B{"Codec<br/>fatal?"}
  B -->|yes| C["Mark main unplayable<br/>switch to sub-stream"]
  B -->|no| D{"Sustained stall or<br/>low bandwidth?"}
  D -->|yes| C
  D -->|no| E["Stay on main<br/>probe upswitch later"]
```

Recovery is cautious. After a downswitch, the governor arms an upswitch probe: two good sub-stream samples with throughput above 1.5× the main bitrate earns a retry of full quality, mid-chunk. At chunk boundaries, `shouldRetryMain` applies the same 1.5× rule, or falls back to "no stalls in the window" for native playback that reports no samples. A manual pin or camera switch resets stall history but keeps learned network facts; a data-saver preference can hold playback low regardless of headroom.

## Summary

- The Review page is a DVR timeline: review segments grouped by severity (`alert`, `detection`, `significant_motion`), fetched with SWR and kept live by WebSocket review updates.
- The timeline is **virtualized** — only visible 8-pixel segments are rendered, recycled as Maya scrolls — with a draggable red **handlebar**, **zoom levels**, a **minimap summary**, and blue **export handles** for cutting clips.
- Hovering a card plays a lightweight **preview MP4** when one exists for that hour, or **cached `.webp` frames** for the current or previous hour. Scrubbing talks to the preview, not the full player.
- Full playback is HLS over concatenated recording segments. `DynamicVideoController` and `videoUtil.ts` translate wall-clock timestamps to playlist seconds, correcting for the **trimmed first segment** (`calculateInpointOffset`) and **keyframe lead-in** (`duration` minus wall length), and translate player time back for the handlebar.
- `HlsVideoPlayer` forwards stall, bandwidth, startup, and fatal-error signals to `AutoQualityGovernor`, which **downswitches to the sub-stream** on sustained stalls, predictively low bandwidth, slow startup, fatal network errors, or codec failures — and cautiously probes back up when the network recovers.

Maya found her delivery driver at 2:13pm, watched it in full quality, survived a stall on her phone, and exported exactly the clip she needed. Next, in [Schema-Driven Configuration Forms](07_schema_driven_configuration_forms_.md), we will look at how the settings pages Maya used to configure all of this — cameras, zones, roles — are generated automatically from the blueprint's schema instead of being hand-built one form at a time.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
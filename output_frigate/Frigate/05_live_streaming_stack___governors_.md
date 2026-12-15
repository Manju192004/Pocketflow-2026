# Chapter 5: Live Streaming Stack & Governors

Welcome back! In [Real-Time WebSocket Feed](04_real_time_websocket_feed_.md), Maya learned about people and motion the moment they happened — no refreshing.

Now we ask the harder question:

> "How does the actual video get to the browser, and what happens when the network cannot keep up?"

That is the **Live Streaming Stack & Governors** — like a TV that can receive broadcasts from several towers and automatically switches to a weaker tower when reception gets poor.

## Our central example: Maya on hotel Wi-Fi

Maya still has `front_door` and `backyard` from [FrigateConfig & CameraConfig](01_frigateconfig___cameraconfig_.md).

For `front_door`, she configured two live streams via go2rtc:

- `main` — sharp 1080p, great at home
- `sub` — smaller 480p, much less hungry for bandwidth

At home, `main` plays smoothly. One evening she opens Frigate from a hotel:

1. The video stutters, freezes, stutters again.
2. A few seconds later it switches to `sub` on its own — softer, but smooth.
3. Later, the connection improves. After a minute of clean playback, it cautiously tries `main` again.
4. `main` freezes again, so it drops back to `sub` and waits even longer before trying again.
5. Meanwhile, `backyard` is quiet. No person, no motion — so its tile just shows an occasionally refreshed still photo instead of burning bandwidth on full video.

Nobody clicked anything. That automatic ladder — try high quality, step down when it stalls, wait, try again cautiously — is this chapter.

## Key ideas in plain English

### 1. Three ways to receive the same broadcast

Think of three TV towers outside Maya's house. All show the same camera, but they reach the TV differently:

| Mode | Tower analogy | Strength | Trade-off |
|---|---|---|---|
| `mse` | A tower the browser assembles itself, chunk by chunk | Widely supported, good quality | Needs `MediaSource` in the browser |
| `webrtc` | A direct phone-call-style connection | Lowest latency, can carry two-way talk microphone audio | Needs network paths (ICE) that actually connect |
| `jsmpeg` | An old, simple radio signal | Works almost everywhere, low bandwidth | No audio, canvas decoding, plays the camera directly — the last-resort floor |

In code, the mode is just one of three strings:

```ts
type LivePlayerMode = "mse" | "webrtc" | "jsmpeg";
```

`LivePlayer` in `web/src/components/player/LivePlayer.tsx` is the TV set itself. It looks at the chosen mode and mounts the matching player component:

```tsx
if (preferredLiveMode == "webrtc") player = <WebRtcPlayer ... />;
else if (preferredLiveMode == "mse") player = <MSEPlayer ... />;
else if (preferredLiveMode == "jsmpeg") player = <JSMpegPlayer ... />;
```

Each player has the same job — show moving pictures — but a different way of receiving them. MSE and WebRTC play a named *stream* (like `main` or `sub`). JSMpeg plays the *camera* itself, which is why it can serve as the universal floor.

### 2. When nothing is happening, show a still photo

Full video for six dashboard tiles, all day, would melt the network and the CPU — even for cameras where nothing is moving.

So `LivePlayer` asks the activity hook from Chapter 4: is there motion, or is something being tracked right now?

```ts
const cameraActive =
  !showStillWithoutActivity ||
  (windowVisible && (activeMotion || activeTracking));
```

In plain English: "Are we showing stills at all? If yes, only go live when the window is visible *and* something is happening."

When `cameraActive` is false, the tile shows `AutoUpdatingCameraImage` — a still photo that refreshes itself periodically (about every 30 seconds when idle). The moment motion or tracking starts, the real player mounts. When things go quiet again, after a short 500 ms grace period, it drops back to the still and calls `onResetLiveMode` so the mode decision starts fresh next time.

That is why Maya's quiet `backyard` tile is cheap, while `front_door` springs to life the instant a person appears.

### 3. Choosing the tower: `useCameraLiveMode`

Before any player mounts, a hook decides which tower to try. The core decision, `resolveLiveMode` in `web/src/hooks/use-camera-live-mode.ts`, is small enough to read whole:

```ts
if (!mseSupported) {
  mode = isRestreamed && webRTCAvailable ? "webrtc" : "jsmpeg";
} else {
  mode = isRestreamed ? "mse" : "jsmpeg";
}
```

Three questions drive it:

1. **Does this browser support MSE?** It checks for `MediaSource` (or Safari's `ManagedMediaSource`).
2. **Is the stream "restreamed"?** Streams that go through go2rtc can be played by MSE/WebRTC. A direct camera stream cannot — it falls to JSMpeg.
3. **Is WebRTC actually usable?** That answer comes from the probe in Key Idea 4.

Then the user's own saved choice — remember the streaming settings notebook from [Browser Persistence & Overlay State](03_browser_persistence___overlay_state_.md) — may override the default, but only if it is viable. Asking for WebRTC on a stream WebRTC cannot play simply falls back to the auto choice. The same `resolveLiveMode` function is reused by the context-menu "Reset" action, so "reset" and "first guess" can never disagree.

### 4. The WebRTC availability probe: don't guess, test

WebRTC is the fussiest tower. It needs four things to all be true:

1. The browser exposes `RTCPeerConnection` at all.
2. The stream's video codec (say, H.265) is one this browser can decode over WebRTC.
3. The stream's audio codec (if any) is one WebRTC can carry — `OPUS`, `PCMA`, or `PCMU`.
4. The network path actually connects. Behind routers, browsers and servers find each other using **ICE** — candidate addresses plus optional STUN/TURN servers from `go2rtc.webrtc.ice_servers` in the config.

Guessing is useless, so Frigate performs a *real handshake* in `web/src/utils/webrtcProbe.ts`. It opens an actual `RTCPeerConnection`, asks go2rtc for an offer/answer over a WebSocket, exchanges ICE candidates, and waits:

```ts
pc.addTransceiver("video", { direction: "recvonly" });
ws = new WebSocket(wsURL);
pc.createOffer().then((offer) => pc.setLocalDescription(offer))
  .then(() => ws.send(JSON.stringify({ type: "webrtc/offer", value: pc.localDescription?.sdp })));
```

If the ICE connection reaches `connected` or `completed` within about 5 seconds, WebRTC works. If it fails or times out, it does not — no wishful thinking.

Two details make the probe polite and honest:

- **A success is cached for the whole page session.** A failure is cached for only 30 seconds, and only for probes starting from the same stream — networks recover, and a later mount (or the tab becoming visible again) retries.
- **A stream error is not a WebRTC failure.** If go2rtc says "I cannot open that camera's source," that says nothing about WebRTC itself, so the probe moves on and tries the next stream. Only a genuine connection failure stops the search.

The hook `useWebRTCGloballyAvailable` in `web/src/hooks/use-webrtc-availability.ts` turns all this into a verdict with a reason: `browser` (no support), `not-configured` (no candidates/ICE servers *and* the probe against go2rtc's defaults failed), `unreachable` (configured, but the probe failed), or `checking` (still asking). Per-stream codec problems get their own reasons, `video-codec` and `audio-codec`, from the pure helper `evaluateStreamWebRTCAvailability`.

One subtlety: while the probe is still `checking`, `useCameraLiveMode` treats WebRTC as usable. Otherwise every page mount would briefly downgrade Maya's saved WebRTC choice before the cached answer arrives.

```mermaid
flowchart TD
  A["Browser supports RTCPeerConnection?"] -->|no| B["Reason: browser"]
  A -->|yes| C["Codecs playable?<br/>video + audio"]
  C -->|no| D["Reason: video-codec / audio-codec"]
  C -->|yes| E["Real handshake probe<br/>ICE connected?"]
  E -->|yes| F["WebRTC available"]
  E -->|no| G["unreachable / not-configured"]
```

### 5. The governor: a ladder with a cautious driver

Now the heart of the chapter. Maya's streams form a **ladder**, highest quality first:

```text
rung 0: main   (1080p)
rung 1: sub    (480p)
rung 2: jsmpeg floor  ← always playable, always last
```

The `LiveStreamGovernor` in `web/src/components/player/LiveStreamGovernor.ts` decides which rung Maya is on. It does not watch pixels — it watches one simple ratio per health sample:

> In the last second of *real* time, how many seconds of *video* actually arrived?

Each player reports samples of this shape every second:

```ts
onHealthSampleRef.current?.({
  bytes: bytesReceived - lastBytesReceived,
  mediaSeconds: timeDiff - frozen,
  wallSeconds: timeDiff,
});
```

**Bytes** arrived, **wallSeconds** passed, and **mediaSeconds** is how much actual video those bytes represented. WebRTC computes media time from its stats, subtracting freeze time. MSE computes it from how far the buffered end of the video moved. If media time keeps up with wall time, playback is clean. If media time falls behind while bytes still arrive, the link is congested — that is the governor's evidence for stepping down.

```mermaid
flowchart TD
  S["Health sample<br/>bytes, mediaSeconds, wallSeconds"] --> W{"Warmup<br/>first 3s?"}
  W -->|yes| I["Ignore:<br/>go2rtc bursts its cache<br/>when a player attaches"]
  W -->|no| C{"media / wall<br/>below 0.85?"}
  C -->|yes| R["Reset clean clock<br/>record deficit"]
  C -->|no| K["Clean playback"]
  R --> D{"Sustained deficit<br/>2s in 10s, or<br/>6s in 60s?"}
  D -->|yes| DOWN["Step down one rung"]
  D -->|no| K
  K --> U{"Clean for<br/>60s+?"}
  U -->|yes| UP["Cautiously try<br/>one rung up"]
```

Three thresholds keep the driver from being jumpy:

- **Warmup (3s):** samples right after connecting are ignored. go2rtc bursts its cached frames when a consumer attaches, which would look like magic free bandwidth.
- **Sustained deficit:** if the *net* shortfall (slow seconds minus fast seconds, so one fast second can forgive one slow one) reaches 2 seconds within a 10-second window, step down. Keyframes make delivery bursty, so a single bad second must not panic anyone.
- **Chronic deficit:** if *low* samples (media/wall below 0.85) pile up 6 seconds of deficit within 60 seconds, step down too. This catches repeated short stalls that never quite trigger the sustained window.

Zero-byte samples are ignored by the governor entirely — a completely dead stream is the player's own stall watchdog's job (both MSE and WebRTC players report a `stalled` error after a few seconds without progress), not evidence about which rung to pick.

### 6. Errors: step down, but know when *not* to blame the rung

Health samples are soft evidence. Player errors are hard evidence, and `LiveStreamGovernor.playerError` handles them:

```ts
if (error === "mse-codec") {
  this.unplayable.add(rung);   // proof: never retry this rung this session
  return this.stepDown();
}
```

- **`mse-codec` is proof.** go2rtc answered "codecs not matched" — that rung will never play in this browser. It is marked *unplayable* and skipped forever (for this tab session), and the UI can show the reason as `codec`.
- **A stall on a live camera is the viewer's link.** If the camera itself is online (checked with `isCameraOffline` from Chapter 4's stats), step down.
- **An offline camera fails every rung alike.** If the source is dead, stepping down helps nobody, so the governor returns `false` and hands the error to the player's error-fallback latch instead.
- **At the floor, there is nowhere to step.** The governor also returns `false` there.

Returning `true` means "auto handled it, I moved the ladder." Returning `false` means "not mine to fix."

### 7. Backing off: try again, but wait longer each failure

Stepping down is easy. The art is trying higher quality again without flapping up and down every minute.

When playback has been *clean* — no low samples — for a full wait period, `tick()` (called once per second) tries exactly one rung up:

```ts
if (now - this.cleanSinceTs < this.upswitchWaitMs) return;
const target = this.nextPlayableAbove(this.snapshot.rung);
if (target === undefined) return;
this.probationUntil = now + PROBATION_MS;  // 30s trial period
this.moveTo(target);
```

The new rung is on **probation** for 30 seconds. Two outcomes:

- **It survives probation:** the backoff resets. The next try-up only needs the base 60 seconds of clean playback.
- **It fails during probation:** the wait *doubles* — 60s → 120s → 240s, up to a 10-minute cap. Maya's hotel Wi-Fi gets tried again eventually, but not every minute.

This is the same patience a good driver shows: try the faster road, and if it jams immediately, wait longer before trying it again.

### 8. The glue: `useAutoLiveStream`

The governor is a plain class with no timers of its own — time comes from an injected clock and the owner calls `tick()` once a second. The hook `useAutoLiveStream` in `web/src/hooks/use-auto-live-stream.ts` is that owner:

```ts
const key = `${cameraName}|${streams.join(",")}`;
if (!governor) governor = new LiveStreamGovernor(streams.length + 1);
governors.set(key, governor);
```

One governor per camera ladder is kept for the whole tab session, so closing and reopening a camera resumes where auto settled instead of optimistically restarting at the top rung. The hook then maps the governor's rung back to a stream name:

```ts
streamName: selected ? streams[Math.min(rung, floor - 1)] : undefined,
atFloor: selected && rung === floor,
```

Notice the floor: when the rung *is* the floor, the stream name clamps to the lowest real stream, but `atFloor` tells `LivePlayer` to actually mount JSMpeg instead.

The hook also enforces politeness rules:

- **History resets on pause, pin, remount, or hidden tab.** Evidence gathered before you paused the player (or switched to the microphone, or a debug view took over) must not count against the rung afterwards. A hidden tab delivers no samples, so its time is never "clean" time.
- **Data Saver holds low.** If the browser reports `navigator.connection.saveData`, the governor is told to hold the lowest playable stream and never upswitch past it — it may climb out of the JSMpeg floor, but no higher.
- **It only acts when auto is selected and nobody else owns the player.** Microphone, debug, forced low-bandwidth, and the error-fallback latch all outrank the governor.

## What happens step-by-step

Maya opens `front_door` on hotel Wi-Fi:

```mermaid
sequenceDiagram
    participant M as Maya browser
    participant LP as LivePlayer
    participant PB as WebRTC probe
    participant PL as MSE player
    participant GV as Governor
    M->>LP: open front_door
    LP->>PB: is WebRTC usable?
    PB-->>LP: yes, cached pass
    LP->>PL: play main via MSE
    PL-->>GV: health samples, media falling behind
    GV-->>LP: step down to sub
    LP->>PL: remount on sub
```

1. Maya opens Live. `useCameraLiveMode` resolves the mode: MSE is supported, `main` is restreamed, so the default is `mse` on rung 0.
2. `LivePlayer` mounts `MSEPlayer` for `main`. The player negotiates codecs with go2rtc and starts appending video segments.
3. Every second, the player sends health samples. At first they are ignored (warmup), then they show media arriving at only ~0.6× wall time.
4. Within about ten seconds, the sustained deficit hits 2 seconds. The governor steps down to `sub`. `LivePlayer` remounts the player on the new stream — capturing the last video frame onto a canvas first, so the switch shows a frozen frame instead of a black flash.
5. `sub` plays cleanly. After 60 clean seconds, the governor tries `main` again on probation. It freezes within 30 seconds, so the governor drops back to `sub` and doubles the wait to 120 seconds.
6. Meanwhile `backyard` has no motion, so its tile never mounts a player at all — just the refreshing still photo.

## Deeper look at the real files

### `web/src/components/player/MsePlayer.tsx` — assembling the broadcast

The browser tells go2rtc which codecs it can decode, and go2rtc answers with one concrete codec string:

```ts
sendWithTimeout(
  { type: "mse", value: codecs(MediaSource.isTypeSupported) },
  (fallbackTimeout ?? 3) * 1000,
)
```

If go2rtc cannot match any of them, it replies with an error containing "codecs not matched" — and that is exactly the `mse-codec` error the governor treats as proof. The player also keeps itself near the live edge: it gently speeds up playback when the buffer grows, or jumps straight to the live edge on Safari/iOS, and reports `stalled` if buffering stops making progress.

### `web/src/components/player/WebRTCPlayer.tsx` — the direct connection

WebRTC uses the same offer/answer dance as the probe, but for real playback — plus a *separate* send-only audio connection for two-way talk, so toggling the microphone never reloads the video. Its health samples come from `getStats()`: bytes received, and media time with freeze durations subtracted, so a freeze that ends mid-sample is charged its full length instead of looking like a sudden burst of free video.

### `web/src/components/player/JSMpegPlayer.tsx` — the floor

JSMpeg connects straight to `live/jsmpeg/{camera}`, decodes in a canvas (WebGL/WASM when allowed), and reports basic stats. It has no audio and no stream ladder of its own — which is precisely why it is the floor: it almost always works, at a price everyone understands.

### `web/src/hooks/use-webrtc-availability.ts` — verdicts with reasons

The decision logic is split into a pure function, `evaluateStreamWebRTCAvailability`, so it can be exercised without React. Global reasons are logged once per config signature (candidates + ICE servers + stream list); if Maya edits `go2rtc.webrtc` in the config from Chapter 1, the signature changes, the cached probe is reset, and the next visit re-tests reality instead of trusting a stale answer.

### `web/src/components/player/LiveStreamGovernor.ts` — a class with no timers

Everything time-based is injected: the clock defaults to `Date.now`, and the owner calls `tick()` once a second. That makes the whole policy — warmup, windows, probation, backoff — testable with a fake clock. Its `reasonAt` also explains *why* the current rung was chosen, for display: `floor` (bottom rung), `codec` (higher rungs proven unplayable), `saveData` (data saver holding low), or `bandwidth` (stepped down for congestion).

## Summary

- `LivePlayer` is the TV set: it mounts MSE, WebRTC, or JSMpeg based on the resolved mode, shows a refreshing still photo when nothing is happening, and covers stream switches with the last frame.
- `useCameraLiveMode` picks the starting tower from browser support, whether the stream is restreamed through go2rtc, WebRTC availability, and the user's saved preference.
- WebRTC availability is never guessed: browser support, per-stream video/audio codecs, ICE server configuration, and a real handshake probe (cached, with stream errors distinguished from connection failures) produce a verdict with a reason.
- `LiveStreamGovernor` runs the ladder — config-order streams plus the JSMpeg floor — watching media-seconds delivered versus wall-seconds elapsed, stepping down on sustained or chronic deficits and on codec errors, and cautiously trying one rung up after clean playback with doubling backoff.
- `useAutoLiveStream` owns one governor per camera per tab, ticks it once a second while visible, resets its evidence on pause/hidden/remount, and honors Data Saver.

Maya's hotel Wi-Fi now degrades gracefully instead of freezing forever — and her quiet backyard costs almost nothing. Next, in [Recording Timeline & Playback](06_recording_timeline___playback_.md), we will leave live towers behind and learn how Frigate scrubs through the recordings it has been saving all along.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
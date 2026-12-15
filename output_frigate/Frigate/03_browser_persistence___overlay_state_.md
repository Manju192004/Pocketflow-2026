# Chapter 3: Browser Persistence & Overlay State

Welcome back! In [Auth, Roles & Per-Camera Access](02_auth__roles___per_camera_access_.md), we learned how Frigate knows *who* you are — Maya the admin, Leo the viewer, or Sam the dog-sitter who can only see the backyard.

Now we ask a different question:

> "How does the app remember what *you personally* like, after you refresh the page?"

That is **Browser Persistence & Overlay State** — like a notebook kept in the browser, plus a sticky note for the page you are on right now.

## Our central example: Maya and Leo share a kitchen tablet

Maya and Leo both use the same tablet in the kitchen to check their cameras from [FrigateConfig & CameraConfig](01_frigateconfig___cameraconfig_.md): `front_door` and `backyard`.

- **Maya** likes playback at `2x`, camera names hidden, and she usually leaves `backyard` open.
- **Leo** likes playback at `1x`, camera names shown, and he usually leaves `front_door` open.

They run into three problems:

1. **Refresh forgets everything.** Maya sets `2x`, refreshes the page, and it is back to `1x`.
2. **They overwrite each other.** If there is only one setting called `playbackRate`, whoever changed it last wins for both people.
3. **The URL gets ugly.** To remember "I picked backyard", a naive app would make the address `/live?camera=backyard&tab=...` longer and messier every click.

Later, Maya also gets a new phone and wishes she could copy all her tablet preferences over in one go.

This chapter is the layer that solves all three wishes.

## Key ideas in plain English

### 1. A per-user notebook, kept in the browser — not on the server

Think of the server config from Chapter 1 as the *house rules*: which cameras exist, their fps, their zones. Everyone shares those.

Personal preferences are different. They are a *notebook*:

- Your playback speed does not need to be sent to the server.
- It should survive closing and reopening the browser.
- It should load fast, without a network trip.

Browsers have a built-in database for exactly this called **IndexedDB**. Frigate uses a tiny wrapper library, `idb-keyval`, with just three verbs: `get`, `set`, and `del`.

The simplest hook, `usePersistence`, is like `useState` with a superpower — it remembers:

```ts
const [quality, setQuality, loaded] =
  usePersistence("recordingQuality", "auto");

// later, when the user picks a new quality:
setQuality("main"); // saved to IndexedDB
```

It returns `[value, setter, loaded, deleteValue]`, just like a state hook, plus a `loaded` flag. That flag matters because reading from IndexedDB takes a moment, like sending a runner to fetch the notebook from another room. Until the runner returns, `loaded` is `false` and the value is still the default.

### 2. Two kinds of notebooks: per-user and per-device

If Maya and Leo share one notebook, they will keep overwriting each other. So most preferences get a **namespaced** key — the key gets a label saying whose notebook it is in:

| Hook | Stored key | Whose setting is it? |
|---|---|---|
| `useUserPersistence` | `playbackRate:maya` | Only Maya's |
| `useUserPersistence` | `playbackRate:leo` | Only Leo's |
| `usePersistence` | `recordingQuality` | This device, whoever is using it |

That colon-and-username suffix is called a *namespace*. It is the whole trick: same setting name, separate drawers.

Plain `usePersistence` still exists for **device-level** settings — things that describe this screen or player, not this person. In the export list later you will see examples like `recordingQuality` and `chat-auto-scroll` marked as not namespaced.

### 3. Wait until we know who is holding the notebook

Remember from Chapter 2 that `AuthProvider` fetches `/profile` asynchronously. On the very first moment the app loads, we do not yet know if the user is Maya or Leo.

If the hook guessed too early, it might read or write the wrong drawer. So `useUserPersistence` simply refuses to answer until auth has finished loading:

```ts
if (auth.isLoading) {
  return [undefined, setValue, false, deleteValue];
}
```

No value, not loaded yet — please wait a moment. Pages that care about this check the `loaded` flag before rendering controls.

One friendly exception: if auth is disabled entirely (a solo home setup), the username is `"anonymous"`, and the key stays bare. There is only one person to confuse things with, so no drawer label is needed.

Here is what real settings look like in `web/src/views/settings/UiSettingsView.tsx`:

```ts
const [autoLive, setAutoLive] =
  useUserPersistence("autoLiveView", true);
const [playbackRate, setPlaybackRate] =
  useUserPersistence("playbackRate", 1);
```

Maya's `playbackRate` and Leo's `playbackRate` are two different IndexedDB entries, even though the code looks identical.

### 4. Moving house: lazily migrating the old notebook

Older versions of Frigate stored settings under bare keys like `playbackRate`, before per-user notebooks existed. When Maya upgrades, her old `2x` is sitting in the old drawer.

An eager app might try to move every old key at once — but it does not know which keys exist, or which pages Maya will ever open. Instead, migration is **lazy**: it happens the first time a hook for that key actually runs for that user.

1. Look in Maya's drawer: `playbackRate:maya`. Found? Done.
2. Not found, and never migrated before? Look in the old bare drawer.
3. Found a value there? Copy it to Maya's drawer, delete the old copy.
4. Remember "already migrated" so we never peek at the old drawer again — even if Maya later deletes her setting, the old value must not resurrect.

That memory is itself stored in IndexedDB under `frigate-migrated-user-keys`, as a list of keys per username. Think of it as a checklist on the moving truck: "Box `playbackRate` — moved, do not move again."

```ts
const legacy = await getData(key);
if (typeof legacy !== "undefined") {
  await setData(namespacedKey, legacy);
  await delData(key);
  await markKeyAsMigrated(username, key);
}
```

If Maya never opens the Recordings page after upgrading, her old `playbackRate` simply stays in the bare drawer for now. The export code in Key Idea 7 knows how to look there as a fallback.

### 5. Overlay state: a sticky note plus the notebook

Persistence alone has a gap. Suppose Maya clicks `backyard` in the Live view, then navigates to Explore, then presses Back. Should the Live view still show `backyard`? Yes — but a page reload is a different trip, and the notebook handles that.

Frigate combines two memories:

- **Router location state** — a sticky note attached to the current page visit. It is *not* in the URL text, so the address bar stays clean: just `/live`.
- **The persisted notebook** — the backup copy that survives reloads and closed tabs.

The winning value is chosen in priority order:

```mermaid
flowchart TD
  A["1 Router state"] --> B{"present?"}
  B -->|yes| R["Show value"]
  B -->|no| C["2 Notebook, then 3 Default"]
  C --> R
```

In code, that is one readable line: `overlayStateValue ?? persistedValue ?? defaultValue`. The `??` operator means "use the left side unless it is missing."

Using it looks like this:

```ts
const [camera, setCamera] =
  useUserPersistedOverlayState("camera", "front_door");
```

When Maya picks `backyard`, the setter updates *both* memories at once:

```ts
setPersistedValue(value);
const nextState = { ...loc.state, [key]: value };
navigate(loc.pathname, { state: nextState, replace });
```

So the sticky note updates for this visit, the notebook updates for future visits, and the URL never grows a `?camera=...` tail.

There are three flavours of the hook, from simplest to most complete:

| Hook | Sticky note | Notebook |
|---|---|---|
| `useOverlayState` | yes | no — forgets on reload |
| `usePersistedOverlayState` | yes | plain, per-device |
| `useUserPersistedOverlayState` | yes | per-user, with migration |

A cousin worth knowing: `useSearchEffect` handles incoming links. If someone sends Maya a link with a `?something=...` parameter, the hook reads it once, converts it into overlay state, and then strips it from the URL. Clean address bar, selection kept.

### 6. One big notebook page: streaming settings

Some settings are used by many components at once. Streaming choices — for each camera group and camera: which stream, `smart` or continuous, which player — are stored as *one* big object under the single key `streaming-settings`.

A provider component, `StreamingSettingsProvider`, loads that object once and shares it through context (the same shared-memory idea as `AuthProvider` in Chapter 2). It is built directly on `useUserPersistence`:

```ts
const [saved, setSaved, loaded] =
  useUserPersistence("streaming-settings");
```

It also guards against a classic accident: on startup, before the notebook has loaded, the in-memory value is an empty object `{}`. Writing *that* back would erase Maya's saved settings. So the provider only adopts the saved value once `loaded` is true, and only writes back when the object is non-empty. These settings later feed the players described in [Live Streaming Stack & Governors](05_live_streaming_stack___governors_.md).

### 7. Moving the notebook to a new device: export & import, guarded by Zod

Back to Maya's new phone. In UI Settings there are Export and Import buttons. Export downloads one JSON file containing three sections: `layouts` (dashboard tile arrangements), `streaming`, and `preferences`.

A single list, `TRANSFER_KEYS` in `web/src/utils/uiSettingsTransfer.ts`, is the source of truth for what may travel. Each entry says: the key name, which section it belongs to, whether it is namespaced per-user, and — crucially — a **Zod schema** describing what a legal value looks like. Zod is a library that checks values at runtime and reports success or failure without crashing.

```ts
{
  key: "liveFallbackTimeout",
  section: "preferences",
  namespaced: true,
  schema: z.number().int().min(1).max(60),
},
```

Why check so carefully? An import file is untrusted text. If a damaged file said `liveFallbackTimeout: "banana"` or `9999`, writing it blindly would crash the settings page that reads it. So on import, **every preference is validated against its own schema before anything is written** — invalid entries are simply skipped. Examples from the real list: `weekStartsOn` must be `0` or `1`, `playbackRate` must be positive and at most `64`, `exploreGridColumns` must be between `1` and `12`.

```mermaid
flowchart TD
  A["Pick JSON file"] --> B["Parse + Zod check"]
  B --> C["Show summary dialog"]
  C --> D["Write valid keys only"]
  D --> E["Reload app"]
```

Export is the mirror image — read every key in the list (falling back to the old bare key if a view was never opened since upgrading), then download:

```ts
const payload = await buildExportPayload(
  Object.keys(config.camera_groups), config.version, username,
);
downloadJson(payload, exportFileName(new Date()));
```

On import, streaming settings are *merged* camera-by-camera rather than replaced, so a camera configured only on the new phone survives:

```ts
merged[group] = { ...existing[group], ...cameras };
// cameras only on this device survive the import
```

Layouts get one special rule: a layout only renders in the mode (natural-aspect on or off) that built it. So importing layouts also sets `naturalAspectLayout` to match the file, and that layout value wins over the preferences section if both mention it.

Finally, the app reloads the page after an import. That sounds drastic, but it is protective: components still holding old in-memory values would otherwise write them back over the freshly imported ones.

## What happens step-by-step

Here is Maya opening UI Settings for the first time after logging in:

```mermaid
sequenceDiagram
    participant Page
    participant Hook
    participant DB as IndexedDB
    Page->>Hook: load playbackRate
    Hook->>DB: after auth ready, get playbackRate:maya
    DB-->>Hook: 2 (or migrate old bare key)
    Hook-->>Page: value 2, loaded true
```

1. The settings page calls `useUserPersistence("playbackRate", 1)`. The hook shows the default `1` and `loaded: false` for a blink.
2. The hook waits for `AuthProvider` to finish, learns the username is `maya`, and computes the key `playbackRate:maya`.
3. It reads IndexedDB. If Maya's drawer is empty, it checks the old bare key, migrates what it finds, and marks the key as migrated.
4. It returns the real value `2` with `loaded: true`. The page now shows `2x`.
5. Later, if Maya changes it to `4`, the setter updates the screen immediately and writes `playbackRate:maya = 4` to IndexedDB. Refresh the page — step 3 finds `4`.

## Deeper look at the real files

### `web/src/hooks/use-persistence.ts` — the smallest notebook

This is the plain per-device hook. It holds the default in state, loads the stored value in an effect, writes on every setter call, and its `deleteValue` removes the key and falls back to the default. Everything else in this chapter is a variation on this pattern.

### `web/src/hooks/use-user-persistence.ts` — namespacing, waiting, migrating

Three details are worth noticing beyond the ideas above:

- **A guard against wrong-drawer writes.** The hook remembers which key it loaded (`loadedKeyRef`). If the username or key changes — say, Leo logs in on the same tablet — a stale setter from Maya's session cannot write into Leo's drawer.
- **Failures still finish loading.** If the IndexedDB read rejects, the hook still sets `loaded: true` with the default value. A broken notebook should show defaults, not spin forever.
- **Deleting is namespaced too.** Settings pages clear stored data with a helper:

```ts
await deleteUserNamespacedKey("streaming-settings", username);
await deleteUserNamespacedKey(`${group}-draggable-layout`, username);
```

That is how the "Clear stored layouts" and "Clear streaming settings" buttons in `UiSettingsView.tsx` remove only *your* drawer, not Leo's.

### `web/src/hooks/use-overlay-state.tsx` — sticky note meets notebook

Beyond the priority rule, two small safeguards matter. The setter first checks `Object.is(currentValue, value)` and does nothing if the value is unchanged — no pointless navigation. And it reads the current location through a ref, so the setter always sees the latest location even if it was created during an earlier render.

### `web/src/context/streaming-settings-provider.tsx` — one load, shared everywhere

The provider adopts the persisted object only after loading finishes, and writes back only when the object has content. Those two guards are the difference between "remember my streaming choices" and "erase my streaming choices on every startup."

### `web/src/views/settings/UiSettingsView.tsx` and `web/src/utils/uiSettingsTransfer.ts` — export & import

The import path is deliberately staged:

1. **Parse.** `parseUiSettingsFile` checks, in order: is it valid JSON? Is its `type` exactly `frigate-ui-settings`? Is its `version` not newer than the app understands? Does the whole file match the top-level Zod schema? Each failure maps to a friendly toast message.
2. **Summarize.** `summarizeImport` counts layouts, streaming cameras, and *valid* preferences, and warns about groups or cameras this device does not know. A file with nothing importable is rejected here, before any dialog.
3. **Confirm.** A dialog shows the summary; the user picks which sections (layouts / streaming / preferences) to apply.
4. **Apply, then reload.** `applyImportPayload` writes only validated entries. If a write fails partway, the view sets a `sessionStorage` flag, reloads anyway (so stale in-memory state cannot overwrite the partial import), and shows an error toast after the reload.

Notice the design echo from Chapter 1: `TRANSFER_KEYS` is a single list that both export and import read from, so the two directions can never quietly disagree about which keys exist or how they are namespaced.

## Summary

- Browser persistence is a notebook in IndexedDB, kept in the browser instead of on the server. `usePersistence` is the plain per-device version; `useUserPersistence` namespaces keys by username (`playbackRate:maya`), waits for auth to finish loading, and lazily migrates legacy bare keys on first use.
- The `loaded` flag and a migrated-keys checklist prevent the classic accidents: showing wrong defaults, writing to the wrong user's drawer, and resurrecting deleted values.
- Overlay-state hooks combine router location state (a sticky note, invisible in the URL) with persisted values, using the priority *router state → notebook → default*. Selections survive navigation, back/forward, and reloads — without polluting the address bar.
- Streaming settings are one big namespaced object shared through a provider, loaded once and guarded against empty writes.
- UI-settings export/import moves the whole notebook between devices as one JSON file. Imports are parsed and validated with Zod — the whole file first, then every preference key individually — and only valid entries are ever written.

Maya's tablet now remembers that she likes `2x` playback and the backyard camera, Leo's preferences stay in his own drawer, and Maya's new phone can import the whole notebook in one file. Next, in [Real-Time WebSocket Feed](04_real_time_websocket_feed_.md), we will leave the notebook behind and look at how live events stream into the app the moment they happen.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
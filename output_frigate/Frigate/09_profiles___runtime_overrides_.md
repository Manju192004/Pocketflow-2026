# Chapter 9: Profiles & Runtime Overrides

Welcome back! In [Zones, Masks & Polygon Canvas](08_zones__masks___polygon_canvas_.md), Maya drew a `driveway` zone on her camera image. Renaming that zone even had to update profile overrides that mentioned it.

Now Maya asks a new question:

> "What if the same camera should behave differently at night — without rewriting the whole config every evening?"

That is **Profiles & Runtime Overrides** — layered clothing over the base config, plus live switches that drift away from it.

## Our central example: Maya's night mode

Maya still has `front_door` and `backyard` from [FrigateConfig & CameraConfig](01_frigateconfig___cameraconfig_.md). As an `admin` from [Auth, Roles & Per-Camera Access](02_auth__roles___per_camera_access_.md), she wants:

| | Daytime base config | Night profile |
|---|---|---|
| `front_door` snapshots | on | off — moths trigger them all night |
| `front_door` motion | normal threshold | more sensitive |
| `backyard` | unchanged | unchanged |

She does **not** want to edit YAML at sunset and undo it at sunrise. She wants a named jacket called `night` that she can put on and take off.

A second problem appears later. Leo turns snapshots off for `front_door` from Home Assistant during a party. The next morning the YAML still says `enabled: true`, but the running camera behaves as if it is off. If the settings form blindly shows the live value, Maya might save the wrong thing. If it blindly shows YAML, she might think snapshots are on when they are not.

Profiles solve the first problem. Runtime overrides solve the second — by showing the saved value *and* flagging where live state differs.

## Key ideas in plain English

### 1. Two different layers — do not confuse them

Think of the base config as clothes in a closet. A profile is a jacket you put over them for the night. A runtime override is different: someone flipped a smart switch in another app, so the house behaves differently from what the closet label says.

```mermaid
flowchart TD
  Y["YAML base config"] --> P["Night profile merges over"]
  P --> R["Running camera"]
  H["UI / MQTT / Home Assistant"] --> R
  Y -.-> F["Form shows YAML value"]
  R -.-> F
  F --> B["Badge if values differ"]
```

- **Profile:** saved, named, reversible. Take the jacket off and the base outfit is unchanged.
- **Runtime override:** live drift. It persists across restarts and wins over YAML until that field is saved again.

### 2. A profile is a named bundle of per-camera overrides

A profile only overrides the sections it lists, for the cameras it lists. Everything else falls through to the base config — the same inheritance idea as global vs. camera in Chapter 1, one layer deeper.

```yaml
profiles:
  night:
    friendly_name: Night
cameras:
  front_door:
    profiles:
      night:
        snapshots: { enabled: false }
```

Read it as: "There is a profile whose ID is `night` and whose display name is Night. On `front_door` only, when it is active, snapshots are off." `backyard` has no `night` section here, so Night changes nothing there. She could add a `motion:` section under the same `night:` key to make motion more sensitive at night.

### 3. When active, it merges over — and `base_config` keeps the original

When Maya activates Night, the backend merges it over the camera. The running `front_door` now reports snapshots off.

But the backend also sends a snapshot called `base_config`: the pre-profile values. That is the photocopy of the outfit *before* the jacket went on.

Why does that matter? When Maya opens settings to edit the daytime base config, the form reads `base_config`, not the night-merged values. She can fix daytime settings while Night is active, without accidentally baking night values into the base. Editing the profile itself is a separate choice in the dropdown described next.

### 4. Colored badges make the layer visible

Profiles get a stable color per profile, shown as a dot and badge everywhere. The same profile always gets the same color, because colors are assigned by sorted position in the profile list:

```ts
const sorted = [...allProfileNames].sort();
const index = sorted.indexOf(profileName);
return PROFILE_COLORS[index % PROFILE_COLORS.length];
```

This is `getProfileColor` in `web/src/utils/profileColors.ts`. With profiles `day` and `night`, sorted order gives them the same two colors on every page, every visit — pink, violet, lime, and so on from a fixed palette. No random rainbow per page load.

On a settings section page from [Schema-Driven Configuration Forms](07_schema_driven_configuration_forms_.md), a dropdown chooses *which layer you are editing*:

```tsx
<ProfileSectionDropdown
  editingProfile={editingProfile}
  onSelectProfile={onSelectProfile}
  hasProfileData={hasProfileData}
/>
```

Pick **Base Config** to edit the outfit in the closet. Pick **Night** (with its colored dot) to edit only the jacket. A profile with no overrides for that camera is labelled "No overrides," so Maya is never editing thin air by accident. The page badge likewise switches from "this camera overrides global" to "this profile overrides the base," and deleting from that page removes just that profile's section — the base stays untouched.

### 5. Creating, activating, and deleting a profile

Creating a profile only writes its definition. It does not activate it:

```ts
await axios.put("config/set", {
  requires_restart: 0,
  config_data: {
    profiles: { [id]: { friendly_name: friendlyName } },
  },
});
```

In plain English: "Add profile `night`, display it as Night, no restart needed." The ID is validated with Zod in `ProfilesView.tsx` — at least two characters, no period (a period would look like a nested path), and not already taken. The friendly name is just a label and can be renamed later without breaking anything, because references use the ID.

Activating is a separate call, to every camera at once:

```ts
await axios.put("camera/*/set/profile", {
  value: profile ?? "none",
});
await updateProfiles();
```

The `*` means "all cameras." Sending `"none"` takes the jacket off. Afterwards the page refreshes the `"profiles"` cache, so the active-profile selector and badges update everywhere.

Deleting is careful, in `web/src/views/settings/ProfilesView.tsx`: if the profile is active it is deactivated first, then it is removed from the top-level definition *and* from every camera that used it. Writing an empty string `""` is how this config system says "remove this key" — the same trick you saw for zones in Chapter 8.

### 6. Runtime overrides: live toggles that drift from YAML

Runtime overrides come from the live view, MQTT, or Home Assistant — the dispatcher in the backend changes the running camera directly. Only a known list of fields can drift this way, defined in `web/src/utils/runtimeOverrides.ts`:

```ts
export const RUNTIME_TOGGLEABLE_FIELDS = {
  detect: ["enabled"],
  motion: ["enabled", "threshold", "contour_area"],
  record: ["enabled"],
  snapshots: ["enabled"],
  // ...plus audio, birdseye, review, onvif, and more
};
```

Paths are relative to their section, so `motion: ["threshold"]` means the motion threshold of a camera. If a field is not in this list, it cannot drift at runtime, and the form never flags it. That list mirrors the backend's camera command handlers, so frontend and backend agree on what is toggleable.

Leo's party example is exactly this: `snapshots.enabled` is toggleable, Home Assistant flips the live value to off, and that state survives a restart. The YAML never changed.

### 7. Forms show the saved value and flag the drift

So which value should a settings form display? The **saved YAML value** — because that is what the form edits. But it must not pretend that is what is running.

First, the code finds the configured value. There are two possible sources, and it tries them in order:

```ts
const inConfig = get(cameraConfig, `${sectionPath}.${fieldPath}_in_config`);
if (inConfig !== undefined && inConfig !== null) return inConfig;
const base = cameraConfig.base_config?.[sectionPath];
return base ? get(base, fieldPath) : undefined;
```

Some fields have an always-sent sibling like `threshold_in_config`. Others rely on `base_config`, which is only sent while a profile is active. If neither exists — `detect`, `snapshots`, and `birdseye` have no `_in_config` sibling — the function returns `undefined` and honestly stays silent rather than guessing.

Then it compares configured vs. runtime:

```ts
const configured = getConfiguredFieldValue(/* ... */);
const runtime = get(cameraConfig, `${sectionPath}.${fieldPath}`);
if (runtime === undefined) return undefined;
if (isEqual(configured, runtime)) return undefined;
return { configured, runtime };
```

Equal values, or an unreadable configured value, mean "no override to report." Different values produce a small object describing the drift. Before drawing the form, `applyConfiguredToggles` overlays the configured values onto a *copy* of the section data:

```ts
if (!override) continue;
if (result === sectionValue) result = cloneDeep(sectionValue);
set(result, field, override.configured);
```

The copy matters: the original cached config is never mutated, and if nothing drifted the original object is returned unchanged.

Finally, the field gets a badge from `RuntimeOverrideIndicator` in `web/src/components/indicators/RuntimeOverrideIndicator.tsx`. Its tooltip translates the live value into friendly words — booleans become "On"/"Off", lists are joined with commas — and says, in effect: "Saved value shown here; live value is Off."

One subtle cousin: `isSectionRuntimeDisabled` detects "enabled in YAML, off live." A warning in another section that depends on this one being on would otherwise read as a contradiction ("turn on motion" while the motion switch looks on). `resolveMessageKey` swaps in runtime wording for exactly that case.

## What happens step-by-step

```mermaid
sequenceDiagram
  participant M as Maya
  participant S as Settings
  participant B as Backend
  M->>S: activate Night
  S->>B: PUT set/profile night
  B-->>S: merged config + base_config
  M->>S: open Snapshots next day
  S-->>M: YAML On + Overridden Live badge
```

1. Maya activates **Night** in `ProfilesView`. The page sends `camera/*/set/profile` with value `night`.
2. The backend merges Night over `front_door`: snapshots now run off. It keeps serving `base_config` with snapshots on, so daytime editing still works.
3. That evening Leo flips snapshots in Home Assistant. The live value drifts and persists — YAML still says on.
4. The next day Maya opens the Snapshots settings. The form overlays the configured value, so the switch shows **On** (the YAML she is editing), but `getRuntimeOverride` finds live = Off and the field gets an **Overridden Live** badge.
5. Maya understands both facts at once: "YAML says on, camera is running off, and saving this form will write YAML — not silently adopt Leo's toggle."

## Deeper look at the real files

### `web/src/views/settings/ProfilesView.tsx` — the manager page

Beyond create/activate/delete, this page builds an overview: for each profile, which cameras it touches and which sections it overrides. Replay cameras are filtered out, and cameras are sorted by their UI order:

```ts
for (const section of PROFILE_ELIGIBLE_SECTIONS) {
  if (profileData[section] != null) sections.push(section);
}
if (profileData.enabled != null) sections.push("enabled");
```

Each profile row expands to a little table — camera name, then section names like "Motion, Snapshots." That is the answer to "what does Night actually change?" without opening every settings page. Renaming uses the same `config/set` call as creating, but only writes `friendly_name`, leaving the ID (and every merge that references it) untouched.

Deletion, simplified:

```ts
if (activeProfile === deleteProfile) {
  await axios.put("camera/*/set/profile", { value: "none" });
}
const configData = { profiles: { [deleteProfile]: "" } };
// plus the same "" removal under every camera that used it
```

Deactivating first means the running cameras never point at a profile that no longer exists.

### `web/src/types/profile.ts` — two different "active" ideas

Do not confuse these:

```ts
export type ProfilesApiResponse = {
  profiles: ProfileInfo[];
  active_profile: string | null;
  last_activated: Record<string, number>;
};
```

`active_profile` is the one jacket currently worn, system-wide. Separately, `ProfileState.editingProfile` is per camera: which layer *this settings page* is editing right now. That is how `SingleSectionPage` from Chapter 7 decides its mode:

```ts
const currentEditingProfile =
  level === "camera" && selectedCamera
    ? profileState?.editingProfile[selectedCamera] ?? null
    : null;
```

In plain English: "Am I on a camera page, and did Maya pick a profile in the dropdown?" If yes, badge, form values, and the delete-this-layer action all target that profile. One component, three levels: global, camera base, camera profile.

### `web/src/components/settings/ProfileSectionDropdown.tsx` — the layer picker

The dropdown lists Base Config first, then every profile with its color dot and friendly name. Profiles with no data for this camera show a "No overrides" subtitle — a small kindness that prevents Maya from saving an empty layer she did not mean to create. The trigger button shows the currently edited profile's dot and name, or "Base Config," so the layer is visible even with the menu closed.

### `web/src/utils/runtimeOverrides.ts` — the detective

Three helpers do the comparing, all pure functions over the camera config object:

- `getRuntimeOverride` — "has this field drifted?" Returns `{ configured, runtime }` or `undefined`.
- `applyConfiguredToggles` — "show YAML in the form." Overlays configured values onto a deep copy, only when drift exists.
- `isSectionRuntimeDisabled` + `resolveMessageKey` — "a dependent warning would contradict the live camera." Swaps the warning's wording to its runtime variant.

Note the guard at the top of `getRuntimeOverride`: if the field is not in `RUNTIME_TOGGLEABLE_FIELDS` for that section, it returns `undefined` immediately. The badge system can never invent drift for a field the backend cannot toggle.

### `web/src/components/indicators/RuntimeOverrideIndicator.tsx` — the badge

```ts
const displayValue = typeof runtimeValue === "boolean"
  ? (runtimeValue ? "On" : "Off")
  : Array.isArray(runtimeValue)
    ? runtimeValue.join(", ")
    : String(runtimeValue);
```

The badge itself just says "Overridden Live." The tooltip carries the payload: an explanation plus "Live value: Off." That split — tiny badge on the field, details on hover — keeps a settings page readable while never hiding the drift.

### `web/src/utils/cameraClone.ts` — copying the jacket too

When Maya clones a camera, profiles are one of the copyable categories. They are copied wholesale, as a whole dictionary, with no hot-reload topic and a restart required:

```ts
// profiles — wholesale dict replacement; no hot-reload topic
payloads.push({
  basePath: `cameras.${target}.profiles`,
  sanitizedOverrides: cloneDeep(srcProfiles),
});
```

So "clone `front_door` to `garage`" can bring the Night jacket along — but only if the profiles checkbox is selected, because copying a jacket onto a camera that should behave differently all night might not be what she wants.

## Summary

- A **profile** is a named, saved bundle of per-camera section overrides — Maya's Night jacket. When active it merges over the base camera config; sections it does not list fall through unchanged.
- While a profile is active, **`base_config`** preserves the pre-profile values, so settings pages can edit the base layer without baking profile values into it.
- Settings pages make the layer explicit: a **colored dot** (deterministic per profile), a **dropdown** to choose Base Config vs. a profile, badges that name the layer, and a delete action that removes only that layer. `ProfilesView` creates, activates (`camera/*/set/profile`), renames (friendly name only), and deletes profiles — deactivating first if needed.
- **Runtime overrides** are different: live toggles from the UI, MQTT, or Home Assistant that drift from YAML and persist across restarts. Only fields listed in `RUNTIME_TOGGLEABLE_FIELDS` can drift.
- Forms handle drift honestly: they display the **saved YAML value** (via `_in_config` siblings or `base_config`), compare it with the live value using `getRuntimeOverride`, and flag differences with an **Overridden Live** badge whose tooltip shows the live value. Dependent warnings even switch wording when a section is on in YAML but off live.

Maya's `front_door` now wears its Night jacket after dark, Leo's party toggle is visible instead of mysterious, and neither layer can silently rewrite the other. Next, in [Health, Notices & Hardware Checks](10_health__notices___hardware_checks_.md), we will look at how Frigate watches its own health — and tells Maya when something needs attention.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
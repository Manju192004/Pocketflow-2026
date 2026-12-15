# Chapter 7: Schema-Driven Configuration Forms

Welcome back! In [Recording Timeline & Playback](06_recording_timeline___playback_.md), Maya watched a visitor at 2:13pm. But how did she configure the cameras, zones, and detection settings that made that recording possible in the first place?

Now we ask:

> "How does a settings page know what fields to show, without someone hand-writing every single form?"

That is **Schema-Driven Configuration Forms** — like furniture assembled from auto-generated instructions. The parts list generates the manual, and the manual builds the furniture.

## Our central example: Maya tweaks detection

Maya still has `front_door` and `backyard` from [FrigateConfig & CameraConfig](01_frigateconfig___cameraconfig_.md). As an `admin` from [Auth, Roles & Per-Camera Access](02_auth__roles___per_camera_access_.md), she opens Settings and wants to:

1. Change only `front_door` detection from 10 fps to 15 fps
2. Check the global motion threshold that `backyard` inherits
3. See a badge if a camera overrides the global value
4. Get a friendly error if she types a negative fps
5. Get a warning if a change needs a restart

Frigate has hundreds of settings like these. If every field were a hand-written form, adding one new backend setting would mean remembering to update the global page, the camera page, validation, labels, and ordering — everywhere. Miss one place, and the UI and backend quietly disagree.

Instead, the form is **generated** from the backend's description of the config shape.

## Key ideas in plain English

### 1. Three different things: values, shape, and drawing instructions

Keep these three apart and the whole chapter clicks:

| Thing | Plain meaning | Example |
|---|---|---|
| **Config values** | What Maya actually chose | `front_door.detect.fps = 10` |
| **JSON Schema** | The shape those values must follow | `fps` must be a number |
| **uiSchema** | How to draw that shape on screen | `fps` is a number box, `enabled` is a switch |

The backend Pydantic model from Chapter 1 can describe itself as JSON Schema. The frontend fetches that shape separately from the values:

```ts
const { data: config } = useSWR("config"); // values
const { data: schema } = useSWR("config/schema.json"); // shape
```

Values answer "what is it now?" The schema answers "what is allowed?" A library called **RJSF** (React JSON Schema Form) then draws a working form from the shape plus drawing instructions.

### 2. The transformer: cleaning the parts list before building

Pydantic's schema is correct, but it is not quite ready to draw. A transformer in `web/src/lib/config-schema/transformer.ts` prepares it in four steps:

```mermaid
flowchart LR
  A["Raw JSON Schema<br/>from backend"] --> B["Resolve $ref<br/>unwrap nullable"]
  B --> C["Strip hidden fields<br/>build uiSchema"]
  C --> D["RJSF form<br/>ready to draw"]
```

**Step 1: Resolve `$ref` definitions.** Pydantic stores reusable types once, in a dictionary called `$defs`, and fields just point at them:

```json
{ "$ref": "#/$defs/MotionConfig" }
```

The transformer looks up `MotionConfig` in `$defs` and inlines the real definition where the pointer was. It also merges `allOf` inheritance, combining parent and child properties.

**Step 2: Unwrap nullable patterns.** An optional number becomes this in Pydantic's schema:

```json
{ "anyOf": [{ "type": "integer" }, { "type": "null" }] }
```

Left alone, RJSF would draw a confusing type-picker dropdown, and the field could vanish when cleared. The transformer unwraps it to one friendly field:

```json
{ "type": ["integer", "null"] }
```

Same meaning, much better behaved on screen. Nullable enums get `null` added to their allowed list too, so validation agrees.

**Step 3: Strip hidden runtime fields.** Some fields exist only for the backend's internal use — things like `enabled_in_config` or `raw_coordinates`. Maya should never edit them. Just hiding their widget is not enough, because RJSF would still validate them and could complain about server-only `null` values. So the transformer deletes them from the schema itself:

```ts
stripHiddenFieldsFromSchema(schema, [
  "raw_coordinates",
  "genai.enabled_in_config",
]);
```

Patterns can be nested or use wildcards, like `filters.*.mask`, meaning "the `mask` inside every filter."

**Step 4: Build the uiSchema and fill defaults.** The transformer also walks the cleaned schema and writes drawing instructions, and fills in any missing values from schema defaults. Now RJSF has everything it needs.

### 3. Widgets are picked automatically

The uiSchema generation looks at each field's type and chooses a sensible widget:

| Field shape | Widget drawn |
|---|---|
| Has an `enum` list | `select` dropdown |
| Boolean | `switch` |
| Number with minimum and maximum | `range` slider |
| Name contains `password` or `secret` | `password` |
| Array of strings | `tags` |
| Object named like a color | `color` |

It also handles presentation rules from the section config: `ui:order` puts important fields first (with `"*"` meaning "everything else after"), and advanced fields get `advanced: true`, so they start collapsed in an "Advanced" section instead of overwhelming Maya.

In code, the whole preparation for one section is small:

```ts
const detectSchema = extractSchemaSection(schema, "detect");
const { schema: formSchema, uiSchema } =
  transformSchema(detectSchema, options);
```

`extractSchemaSection` cuts out just the `detect` slice of the big schema. `transformSchema` runs the four steps above. Two outputs: clean schema, drawing instructions.

### 4. Section configs add human judgment on top

The auto-generated form knows the *shape*, but not the *meaning*. A per-section config layers meaning on top:

- **Hidden-field rules** — which fields to hide, sometimes depending on context
- **Conditional warning messages** — show a warning only when a certain condition is true
- **Documentation links** — a "Read the documentation" link for that section
- **Restart requirements** — warn Maya that saving this section needs a restart

A hidden-field rule can be a plain string, or a function that inspects the current situation:

```ts
type HiddenFieldEntry =
  string | ((ctx: HiddenFieldContext) => string[]);
```

The context passed to that function includes the full config, the level (`global` or `camera`), the camera name, and the section's saved form data. So a rule can say: "hide these fields *because* of what is currently saved" — not guess from half-typed edits.

Conditional warnings work the same way. A hook filters the section's messages down to the ones whose condition is currently true:

```ts
const active = messages.filter(
  (msg) => msg.condition(context),
);
```

Think of it this way: the schema is the printed stencil, and the section config is the handwritten note in the margin saying "careful — this one needs a restart."

### 5. `SingleSectionPage`: one component, three levels

Every settings page is built from one reusable shell, `SingleSectionPage` in `web/src/views/settings/SingleSectionPage.tsx`. It renders **one** section — say, `detect` — at whichever level Maya is editing:

```tsx
<SingleSectionPage
  sectionKey="detect"
  level="camera"
  selectedCamera="front_door"
/>
```

The same component also renders `level="global"` for house-wide defaults, and it can render inside a profile (previewed in [Profiles & Runtime Overrides](09_profiles___runtime_overrides_.md)) when Maya is editing a profile's overrides for that camera.

Around the form itself, `SingleSectionPage` adds the page furniture:

- The section title and description, translated
- The documentation link, localized to Maya's language
- **Override badges** — at global level, a badge shows cameras that override this section; at camera level, a badge shows "this camera overrides global" (or "this profile overrides the base")
- A **Modified** badge whenever Maya has unsaved edits

```tsx
{level === "global" && <CameraOverridesBadge />}
{isOverridden && <GlobalOverridesBadge />}
{hasChanges && <Badge>Modified</Badge>}
```

Finally, it reports its status upward on every change:

```ts
type SectionStatus = {
  hasChanges: boolean;
  isOverridden: boolean;
  hasValidationErrors: boolean;
};
```

That report is how the parent page knows to enable "Save All," show error counts, and collect pending edits from many sections at once. Maya never loses track of "I changed something on this page but haven't saved yet."

### 6. Errors in human language

RJSF validation errors are technical: `minimum`, `required`, `type`. Nobody wants to read those raw. An error transformer in `web/src/lib/config-schema/errorMessages.ts` translates them — first trying a field-specific message, then a generic one:

```ts
const key = `${fieldPath}.validation.${errorType}`;
if (i18n.exists(key)) message = t(key);
```

So a bad fps value becomes a sentence Maya can act on, in her own language, instead of a JSON Schema keyword. Backend Pydantic errors get the same treatment when they come back from a save attempt.

## What happens step-by-step

```mermaid
sequenceDiagram
  participant M as Maya
  participant P as SingleSectionPage
  participant T as Transformer
  participant F as RJSF form
  M->>P: open front_door Detect
  P->>T: transform detect schema
  T-->>F: clean schema + uiSchema
  F-->>M: fps field, Modified badge
```

1. Maya, logged in as admin, opens Settings for `front_door` and picks the Detect section.
2. `SingleSectionPage` resolves the section config for `detect` at camera level, including its hidden-field rules, doc link, and restart flag.
3. The page extracts the `detect` slice of the schema and runs the transformer: refs inlined, nullable fields unwrapped, hidden fields stripped, widgets chosen.
4. RJSF draws the form using the current config values — `fps: 10` appears in a number field.
5. Maya changes it to `15`. The status flips to `hasChanges: true`, the Modified badge appears, and validation runs immediately.
6. If she types `-5`, the error transformer turns the technical error into a friendly message and `hasValidationErrors` blocks saving. If she types `15`, everything is clean and Save sends the new value to the backend — which re-checks it against the same Pydantic model that generated the form. The form and the backend can never drift apart, because they share one source.

## Deeper look at the real files

### `web/src/lib/config-schema/transformer.ts` — the pipeline

Four functions do the heavy lifting, each matching a step above:

- `resolveSchemaRefs` looks up `$ref` pointers in `$defs`/`definitions`, inlines them, and merges `allOf` blocks (properties and required lists combined).
- `normalizeNullableSchema` unwraps two-branch `anyOf`/`oneOf` patterns containing `null`, recursing into properties, array items, and dictionary values. It also collapses a plain-string-plus-string-enum union into one string field with the enum values kept as `examples`.
- `stripHiddenFieldsFromSchema` deletes hidden properties *and* removes them from `required`, descending through dotted paths and `*` wildcards into `additionalProperties`.
- `generateUiSchema` walks properties recursively, assigning widgets, `ui:order`, hidden widgets, and `advanced` options, with wildcard-aware path matching.

`applySchemaDefaults` rounds it out: missing values are filled from schema defaults, recursing into nested objects and finding the non-null object branch of `anyOf` schemas. The module's public surface (`transformSchema`, `extractSchemaSection`, `applySchemaDefaults`, error helpers) is re-exported from `web/src/lib/config-schema/index.ts`.

### `web/src/views/settings/SingleSectionPage.tsx` — the shell

Beyond the badges, notice how much context it passes down to the actual form renderer, `ConfigSectionTemplate`: the resolved section config, `requiresRestart`, pending-data callbacks for Save All, saving state, and — when a profile is being edited — the profile name, its friendly name, and its color, plus a callback to delete that profile's overrides for this section.

The profile logic is small but important:

```ts
const currentEditingProfile =
  level === "camera" && selectedCamera
    ? profileState?.editingProfile[selectedCamera] ?? null
    : null;
```

In plain English: "Am I editing a camera, and is a profile active for it?" If yes, the badge and the form both switch to profile mode. One component, three levels, no copies.

### `web/src/types/configForm.ts` and `use-config-messages.ts` — context and warnings

`ConfigSectionData` is simply a nested JSON object — the form's raw data. `ConfigFormContext` is the shared clipboard passed to custom renderers and extras: level, camera name, global and camera values, whether anything changed, hidden fields, restart-required fields, doc links, and the full config for rules to inspect.

The warnings hook is deliberately tiny:

```ts
return messages
  .filter((msg) => msg.condition(context))
  .map((msg) => ({ ...msg, messageKey: resolveMessageKey(msg, context) }));
```

Filter by condition, then resolve the message key against the context — which is how a warning can name the specific profile or camera it applies to.

## Summary

- Settings forms are **generated**, not hand-written: the backend Pydantic model produces a JSON Schema, and RJSF draws the form from it — so UI and backend share one source of truth.
- The **transformer** makes that schema drawable: it resolves `$ref`/`$defs` pointers, unwraps nullable `anyOf`/`oneOf` patterns, strips hidden runtime fields from the schema itself, builds a `uiSchema` (widgets, ordering, advanced sections), and applies schema defaults.
- **Section configs** layer human judgment on top: conditional hidden-field rules, conditional warning messages, documentation links, and restart requirements.
- **`SingleSectionPage`** renders one section at global, camera, or profile level, showing override and Modified badges and reporting `hasChanges`, `isOverridden`, and `hasValidationErrors` upward.
- Validation errors are translated into friendly, per-field messages instead of raw schema keywords.

Maya can now change `front_door` to 15 fps with a form she didn't have to build — and when a developer adds a new setting to the backend tomorrow, its form field largely appears by itself. Next, in [Zones, Masks & Polygon Canvas](08_zones__masks___polygon_canvas_.md), we will meet the one big exception to auto-generated forms: zones and masks, which need a drawable canvas instead of ordinary widgets.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
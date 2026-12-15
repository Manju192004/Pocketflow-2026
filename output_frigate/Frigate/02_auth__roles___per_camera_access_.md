# Chapter 2: Auth, Roles & Per-Camera Access

Welcome back! In [FrigateConfig & CameraConfig](01_frigateconfig___cameraconfig_.md) we built the floor plan: Maya's `front_door` and `backyard` cameras, with their settings. Now we need to answer a new question:

> "Who is allowed to walk through which rooms of that floor plan?"

That is **Auth, Roles & Per-Camera Access** — like a bouncer with keycards for individual rooms.

## Our central example: Maya, Leo, and Sam

Maya still has her two cameras from Chapter 1. Now other people need access:

- **Maya** — the owner. She can change the config, see system pages, and manage users. Role: `admin`
- **Leo** — her partner. He can watch both cameras and change his own UI settings and notifications, but he should not rewrite detector settings or delete users. Role: `viewer`
- **Sam** — a neighbor who feeds Maya's dog while she is away. He only needs the `backyard` camera. He should never see `front_door`, and never open system pages. Role: a custom role called `dog_sitter`

| Person | Role | Cameras they see | Admin pages like `/system`? |
|---|---|---|---|
| Maya | `admin` | all | yes |
| Leo | `viewer` | all | no |
| Sam | `dog_sitter` | `backyard` only | no |

Without this system, Frigate would have only two bad options: everyone can do everything, or nobody can log in at all. Roles give each person the smallest keycard that still lets them do their job.

## Key ideas in plain English

### 1. `/profile` is the keycard check

When Sam opens the app, the browser sends its login cookie to the backend and asks: "Who am I?" The backend answers with a small profile:

```json
{
  "username": "sam",
  "role": "dog_sitter",
  "allowed_cameras": ["backyard"]
}
```

This says: Sam is Sam, his keycard type is `dog_sitter`, and that keycard opens only `backyard`. Maya's profile would say `admin`. Leo's would say `viewer`.

### 2. `AuthProvider` remembers the keycard for the whole app

Checking `/profile` once is not enough — every page needs to know who you are. So a component called `AuthProvider` fetches it once and shares the answer with the whole frontend through something called **context**, a shared memory box.

Think of it as the bouncer stamping Sam's hand once at the door, so every room inside can just look at the stamp instead of asking the bouncer again.

### 3. Roles are keycard types

There are two built-in roles:

- **`admin`** — the master key. Everything, all cameras, all pages.
- **`viewer`** — a normal watcher. All cameras for viewing, main pages like Live and Explore, and personal UI settings and notifications. Not system or configuration pages.

Then Maya can invent her own roles. A custom role is simply a name mapped to a subset of cameras, stored in the `auth` section of the blueprint from Chapter 1:

```yaml
auth:
  roles:
    dog_sitter: [backyard]
    # admin / viewer are built-in, they work differently
```

Now she can create a user named Sam and give him the `dog_sitter` keycard.

```mermaid
flowchart TD
  P["/profile for Sam"] --> A["allowedCameras = [backyard]"]
  A --> L["Live: backyard only"]
  A --> B["Birdseye: hidden, needs all"]
  A --> S["/system: blocked, admin only"]
```

This one list, `allowedCameras`, drives almost everything Sam experiences.

### 4. Birdseye is special: it needs *every* camera

Birdseye is the mosaic view that stitches all cameras into one big picture. Imagine a glass elevator that can see into every room — you should only ride it if your keycard opens every room.

So if Sam can only see `backyard`, Frigate hides Birdseye for him entirely. No partial mosaic, no accidental peek at `front_door`.

### 5. There are two locks: doors *and* the backend

The frontend hides pages and cameras Sam should not see — that makes the app pleasant to use. But hiding a button is not real security: a determined person could still call the backend API directly.

So the backend checks the same rules on every API request. The frontend is the polite sign on the door; the backend is the actual lock. Later in this chapter we will see a script that copies those backend rules into the published API documentation, so the docs can never quietly drift out of date.

## What happens step-by-step

```mermaid
sequenceDiagram
  participant SB as Sam browser
  participant AP as AuthProvider
  participant API as Backend
  participant PG as App pages
  SB->>AP: open app
  AP->>API: GET /profile
  API-->>AP: dog_sitter, [backyard]
  AP-->>PG: show backyard only
```

1. Sam opens Frigate. `AuthProvider` asks the backend for `/profile`, sending Sam's login cookie along.
2. The backend replies: Sam, `dog_sitter`, `["backyard"]`. `AuthProvider` stores this in shared context.
3. Sam opens Live. The camera list is filtered to his `allowedCameras`, so he sees only `backyard`.
4. Sam tries to open `/system` by typing the address by hand. A **route guard** checks his role, sees he is not an admin, and sends him to the Access Denied page.
5. Sam looks for Birdseye. Because he does not have every camera, the Birdseye button is not shown at all.

## Deeper look at the real files

### The shared memory: `auth-context.ts` and `auth-provider.tsx`

In `web/src/context/auth-context.ts`, the shared stamp has a simple shape (simplified):

```ts
export interface AuthState {
  user: { username: string; role: string } | null;
  allowedCameras: string[];
  isLoading: boolean;
  isAuthenticated: boolean; // is auth required at all?
}
```

Every part of the app can read this: who you are, your role, and your camera list. `isLoading` matters because on first load we do not know yet — showing the wrong page for a split second would be confusing.

In `web/src/context/auth-provider.tsx`, the fetch itself is small:

```tsx
const { data: profile } = useSWR("/profile", {
  fetcher: (url) =>
    axios.get(url, { withCredentials: true })
      .then((res) => res.data),
});
```

`withCredentials: true` means "send my login cookie with this request." SWR is the same caching library from Chapter 1 — here it caches `/profile` instead of `"config"`.

After the fetch, the provider copies `profile.username`, `profile.role` (defaulting to `"viewer"`), and `profile.allowed_cameras` into the shared state. Two edge cases are handled kindly: if the backend replies `401` (auth required but nobody is logged in), the app knows a login is needed; if auth is disabled entirely, the profile says `anonymous` and the app runs in a relaxed single-user mode.

### Route guards: doors in `App.tsx`

In `web/src/App.tsx`, pages are grouped behind a `ProtectedRoute` guard. Simplified, it looks like this:

```tsx
<Route element={<ProtectedRoute requiredRoles={mainRouteRoles} />}>
  <Route index element={<Live />} />
  <Route path="/explore" element={<Explore />} />
</Route>
<Route element={<ProtectedRoute requiredRoles={["admin"]} />}>
  <Route path="/system" element={<System />} />
  <Route path="/config" element={<ConfigEditor />} />
</Route>
```

The first group — Live, Review, Explore, Exports, Settings — is open to any known role. The second group — System, Config, Logs, Faces, Classification, Chat, Playground, Replay — is admin-only. If Sam visits `/system`, the guard redirects him to `/unauthorized`.

Where does `mainRouteRoles` come from? From the blueprint itself:

```ts
const mainRouteRoles = config?.auth?.roles
  ? Object.keys(config.auth.roles)
  : undefined;
```

It reads the role names out of `config.auth.roles` (Chapter 1's config). The comment in the real code explains why: wait until the config has loaded before deciding, otherwise a custom role like `dog_sitter` might briefly look unknown on a page reload and Sam would be wrongly bounced.

### Hooks: small helpers used everywhere

A **hook** is a small reusable React helper. Three hooks do most of the filtering.

First, `useIsAdmin` in `web/src/hooks/use-is-admin.ts`:

```ts
export function useIsAdmin() {
  const { auth } = useContext(AuthContext);
  const isAdmin =
    (auth.isAuthenticated && auth.user?.role === "admin") ||
    auth.user?.role === undefined;
  return isAdmin;
}
```

Maya gets `true`. Leo and Sam get `false`, so admin-only buttons and settings sections disappear for them. The second line is a safety net: if there is no role information at all (auth disabled, solo home setup), treat the user as admin so Maya can never lock herself out of her own house.

Next, `useAllowedCameras` in `web/src/hooks/use-allowed-cameras.ts` (simplified):

```ts
export function useAllowedCameras() {
  const { auth } = useContext(AuthContext);
  const { data: config } = useSWR<FrigateConfig>("config");
  if (["admin", "viewer"].includes(auth.user?.role ?? "") ||
      !auth.isAuthenticated) {
    return Object.keys(config?.cameras ?? {});
  }
  return auth.allowedCameras || [];
}
```

Admins and viewers get every camera name from the config. Sam, with a custom role, gets only his profile list: `["backyard"]`. The real code also filters out special internal "replay" cameras, which are not real cameras a user should pick. Sidebars, camera pickers, and the Live page all call this hook, so Sam simply never sees `front_door` anywhere.

Finally, `useHasFullCameraAccess` in `web/src/hooks/use-has-full-camera-access.ts` powers the Birdseye rule:

```ts
const enabled = Object.entries(config.cameras)
  .filter(([, cam]) => cam.enabled_in_config)
  .map(([name]) => name);
return enabled.length > 0 &&
  enabled.every((n) => allowedCameras.includes(n));
```

It lists every enabled camera, then checks: is *every single one* in my allowed list? Maya and Leo: yes. Sam: no — so Birdseye stays hidden.

### Managing users and roles: `AuthenticationView.tsx`

Maya creates Sam and his role in Settings, in `web/src/views/settings/AuthenticationView.tsx`. Creating a role saves it into the config blueprint — no restart needed:

```ts
const body = {
  requires_restart: 0, // no restart needed
  config_data: { auth: { roles: { [role]: cameras } } },
  update_topic: "config/auth",
};
axios.put("config/set", body);
```

This writes `dog_sitter: ["backyard"]` into `auth.roles`, exactly the YAML shape we saw earlier. The same screen lists users (fetched via `useSWR("users")`), lets Maya change a user's role or password, and shows each custom role with its camera badges — an empty camera list is displayed as "All Cameras."

Two protective details are worth noticing. The built-in `admin` user cannot be deleted or have their role changed — you cannot throw away the master key. And if Maya deletes the `dog_sitter` role, anyone who had it is first reassigned to `viewer`, so nobody is left with a keycard for a room that no longer exists.

### The backend lock, mirrored into docs: `generate_api_auth_spec.py`

Remember: hiding pages in the frontend is only half the story. The backend enforces the same rules per API endpoint. To keep the published API documentation honest, `generate_api_auth_spec.py` builds the real FastAPI app, inspects each route's auth dependencies, and classifies every endpoint into one of five levels:

```py
PUBLIC = "public"
AUTHENTICATED = "any"
CAMERA = "camera"
ALL_CAMERAS = "all_cameras"
ADMIN = "admin"
```

`CAMERA` means "you must have access to the camera named in this request" — Sam could ask for `backyard` events but not `front_door` events, and the backend would refuse the second one.

The script then annotates each operation in the OpenAPI spec (the machine-readable API description):

```py
operation["security"] = security_for(level)
operation["x-required-role"] = level
annotate_description(operation, ACCESS_NOTES[level])
```

That adds a lock badge in the docs, a machine-readable `x-required-role` field, and a friendly note like "**Access:** Admin role required." The output is written to `docs/static/frigate-api.yaml`, and running the script with `--check` fails CI if the committed docs are stale.

Two clever tricks keep it accurate. It reads the backend's admin-exemption lists directly from the `require_admin_by_default` function instead of copying them, so the script and the backend cannot drift apart. And for handlers that check camera access inside the function body — invisible from the outside — it peeks at the names inside the function's compiled code to spot the check. This is the same philosophy as Chapter 1's schema generator: never hand-write a copy of the rules; generate it from the real thing.

## Summary

- `/profile` is the keycard check: it returns the username, role, and `allowed_cameras`.
- `AuthProvider` fetches that profile once and shares it through `AuthContext` with the whole app.
- `admin` is the master key, `viewer` can watch and tweak personal settings, and custom roles map a name to a subset of cameras.
- Route guards in `App.tsx` keep `/system`, `/config`, and friends admin-only, while main viewing pages accept any known role.
- Hooks filter what each person sees: `useIsAdmin` hides admin controls, `useAllowedCameras` hides forbidden cameras, and `useHasFullCameraAccess` hides Birdseye unless you can see every camera.
- The backend enforces the same rules on every API call, and `generate_api_auth_spec.py` mirrors those rules into the published OpenAPI docs automatically.

Sam can now check on the dog from the backyard — and only the backyard — while Maya keeps full control. Next, in [Browser Persistence & Overlay State](03_browser_persistence___overlay_state_.md), we will look at a different kind of memory: how the app remembers *your own* choices, like which camera you left open, across refreshes — without confusing those personal preferences with who you are allowed to see.

---

Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge)
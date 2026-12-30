# Platform Layer — Types, Service Contract and Test Backend

- **Owner:** Agent 1 (`blood-platform`) — `engine/platform/`.
- **Status:** Pure platform type/contract slice, engine-owned `Platform<B>` service abstraction and deterministic in-memory `TestPlatformBackend` implemented and VM-tested (BE-004/BE-005 pre-work). The real SDL3 backend is **not implemented** (native toolchain and SDL3 are blocked; see `docs/setup.md`). No placeholder implementation reports SDL success.
- **Package:** `engine/platform/` — Blood package `platform`, namespace `platform`, depends only on `core`.
- **Related:** `docs/proposals/platform_graphics_boundary.md` §3–§7, `docs/contracts/m0_spike_contract.md` §2/§6/§8/§10, `ADR/0001`, `ADR/0003` (typed handles, errors), `ADR/0004` (coordinates and data conventions), `docs/setup.md`.

## 1. Scope

Implemented (pure, headless, no SDL/OS/FFI calls):

- Engine-owned window handle (`WindowHandle`), descriptor (`WindowDesc`), metrics (`WindowMetrics`) and pure handle-slot table (`WindowSlots`).
- Normalized event model (`PlatformEvent`) and input enums (`KeyCode`, `MouseButton`, `GamepadId`, `GamepadButton`, `GamepadAxis`) with no SDL constants.
- Internal native-window boundary wrapper (`NativeWindowHandle`) with a single raw-u64 conversion and the `Platform.native_window_handle` accessor.
- Actionable platform error constructors mapped to approved `core.ErrorCode` variants.
- `PlatformBackend` trait (static dispatch, engine-owned types only) and `Platform<B: PlatformBackend>` service owning backend + handles + lifecycle state.
- `TestPlatformBackend`: deterministic in-memory test double with scriptable events, metrics/resize/minimize/restore, native handle values, failure injection and a recorded call log.
- `engine/platform/platform_tests.blood` covering types, service lifecycle/state/errors/order and the test backend.

Not implemented (deferred): the real SDL3 backend (`PlatformBackend` implementation with SDL init/window/event/gamepad translation), native FFI/linking. See §7.

## 2. Files

| File | Contents |
|---|---|
| `lib.blood` | `PACKAGE_VERSION` and package overview. |
| `handle.blood` | `WindowHandle` (`new`, `index`, `generation`), `WindowSlots` (`new`, `create`, `is_alive`, `destroy`, `len`). |
| `window.blood` | `WindowDesc` (`validate`), `WindowMetrics` (`new`, `validate`, `is_minimized`). |
| `events.blood` | `KeyCode`, `MouseButton`, `GamepadId` (`new`, `index`), `GamepadButton`, `GamepadAxis`, `PlatformEvent`. |
| `errors.blood` | `init_failed_error`, `already_initialized_error`, `window_create_failed_error`, `invalid_handle_error`. |
| `service.blood` | `PlatformState`, `PlatformBackend` trait, `Platform<B>` service (`new`, `initialize`, `shutdown`, `state`, `is_initialized`, `window_count`, `backend`, `create_window`, `destroy_window`, `window_metrics`, `pump_events`). |
| `test_backend.blood` | `BackendOp`, `TestPlatformBackend` scripting controls and `impl PlatformBackend for TestPlatformBackend`. |
| `internal.blood` | `NativeWindowHandle` (`to_raw_u64`) and `Platform.native_window_handle` — internal boundary, see §6. |
| `platform_tests.blood` | VM tests for all of the above. |

## 3. Handles, windows and metrics

### 3.1 `WindowHandle`

Engine-owned, copyable value type made of a slot `index` and `generation` (`u32` each), same shape as `core.Handle<T>` and ECS `Entity`. Equality/hash/order-free identity compare both fields; there are no raw pointers or native values.

- A handle is **valid** only while its slot is alive and keeps the same generation (tracked by `WindowSlots` in the service and by the future SDL window registry in BE-005).
- Stale, unknown, out-of-range or double-destroyed handles fail with `INVALID_HANDLE` (`context.field = "window"`) and never resolve to a native window.
- `WindowHandle.new(index, generation)` exists for tests/future internal construction; application code uses handles returned by `Platform.create_window` or `WindowSlots.create`.

### 3.2 `WindowSlots` (pure handle table)

Pure index+generation slot table with no native resources; `Platform<B>` uses it as its window table:

- `new() -> WindowSlots`; `create(mut s) -> WindowHandle`; `is_alive(s, w) -> bool`; `destroy(mut s, w) -> () fails { core.Error }`; `len(s) -> u64` (live handles).
- `create` allocates a new slot with generation `1`, or reuses the most recently freed slot (LIFO) with its generation already bumped by `destroy`.
- `destroy` releases a live slot, increments its generation and pushes the slot to the free list; old handles stay stale. Unknown/stale handles fail with `INVALID_HANDLE` (`context.field = "window"`) and leave the table unchanged.

### 3.3 `WindowDesc`

| Field | Type | Default | Meaning |
|---|---|---|---|
| `title` | `str` | — | Window title. |
| `width` | `u32` | — | Logical width in pixels; must be `> 0`. |
| `height` | `u32` | — | Logical height in pixels; must be `> 0`. |
| `resizable` | `bool` | `true` | Whether the window can be resized. |
| `high_dpi` | `bool` | `true` | Pixel size may differ from logical size. |

`WindowDesc.validate(desc)` fails with `INVALID_ARGUMENT`, `context.field = "width"` or `"height"` (width checked first when both are zero), and a suggestion. Empty titles are allowed.

### 3.4 `WindowMetrics`

| Field | Type | Meaning |
|---|---|---|
| `logical_width`, `logical_height` | `u32` | Logical window size for UI/input mapping; always `> 0` for a live window. |
| `pixel_width`, `pixel_height` | `u32` | Drawable/swapchain size for the renderer; `0` when minimized. |

**Minimized invariant:** `pixel_width == 0 || pixel_height == 0` means the window is minimized (zero drawable extents in either or both dimensions); `WindowMetrics.is_minimized(m)` reports it. Logical dimensions must be greater than `0`; `WindowMetrics.new(lw, lh, pw, ph)` and `WindowMetrics.validate(m)` reject zero logical width/height with `INVALID_ARGUMENT` and `context.field = "logical_width"` / `"logical_height"` plus a suggestion. Pixel dimensions may be zero and are not rejected.

## 4. Normalized events

`PlatformEvent` (engine-owned, `Copy`, `Eq`, `Show`; no SDL values):

| Variant | Payload | Meaning / normalization |
|---|---|---|
| `QuitRequested` | — | OS/app-level quit request. |
| `WindowCloseRequested` | `window: WindowHandle` | User/OS asked to close a window; platform never destroys it implicitly. |
| `WindowResized` | `window`, `pixel_width: u32`, `pixel_height: u32` | New drawable pixel extents (same values as `WindowMetrics`); `0` in either/both = minimized. |
| `WindowFocusChanged` | `window`, `focused: bool` | Focus gained (`true`) or lost (`false`). |
| `KeyChanged` | `key: KeyCode`, `pressed: bool`, `repeat: bool` | `pressed = true` on press and auto-repeat (`repeat = true` only for auto-repeat); `pressed = false` on release. |
| `MouseMoved` | `x, y, dx, dy: f32` | `x`/`y` window-relative logical pixels, origin top-left, +X right, +Y down; `dx`/`dy` relative motion. |
| `MouseButtonChanged` | `button: MouseButton`, `pressed: bool`, `x, y: f32` | Button state with cursor position. |
| `MouseWheel` | `delta_x, delta_y: f32` | Engine-defined wheel steps; positive `delta_y` = wheel up/away from user. |
| `GamepadConnected` | `pad: GamepadId` | Pad slot assigned; valid until disconnect. |
| `GamepadDisconnected` | `pad: GamepadId` | Pad slot invalid afterward; input clears held state. |
| `GamepadButtonChanged` | `pad`, `button: GamepadButton`, `pressed: bool` | Positional button names only. |
| `GamepadAxisMoved` | `pad`, `axis: GamepadAxis`, `value: f32` | Sticks `[-1.0, 1.0]`, triggers `[0.0, 1.0]`. |

Input enums (all `Copy`, `Eq`, `Hash`, `Show`):

- **`KeyCode`** — physical/layout-independent key (mapped from SDL scancodes in the future backend, never SDL keycodes): `Unknown`, letters `A`–`Z`, `Digit0`–`Digit9`, `Escape`, `Enter`, `Tab`, `Backspace`, `Space`, `Minus`, `Equals`, `LeftBracket`, `RightBracket`, `Backslash`, `Semicolon`, `Apostrophe`, `Grave`, `Comma`, `Period`, `Slash`, `CapsLock`, `Left`, `Right`, `Up`, `Down`, `Home`, `End`, `PageUp`, `PageDown`, `Insert`, `Delete`, `LeftShift`, `RightShift`, `LeftCtrl`, `RightCtrl`, `LeftAlt`, `RightAlt`, `LeftMeta`, `RightMeta`, `F1`–`F12`.
- **`MouseButton`** — `Left`, `Middle`, `Right`, `X1`, `X2`, `Unknown`.
- **`GamepadId`** — opaque `u32` slot (`GamepadId.new(index)`, `index()`); copyable and comparable, assigned on connect, invalid after disconnect.
- **`GamepadButton`** — `South`, `East`, `West`, `North`, `Back`, `Guide`, `Start`, `LeftStick`, `RightStick`, `LeftShoulder`, `RightShoulder`, `DpadUp`, `DpadDown`, `DpadLeft`, `DpadRight`.
- **`GamepadAxis`** — `LeftX`, `LeftY`, `RightX`, `RightY`, `LeftTrigger`, `RightTrigger`.

Variant names are the stable identifiers; new variants are appended additively without renames. Do not depend on numeric/ordinal enum values. There is no `as_str()` helper on these enums in this slice.

Not modeled (deferred per proposal non-goals): text/IME input, explicit minimized/restored events (minimized is signalled by `WindowResized`/`WindowMetrics` with a zero pixel dimension), clipboard, drag-and-drop, display enumeration.

## 5. Platform service API and backend trait

### 5.1 `PlatformBackend` trait

Static-dispatch trait (no stored closures, no dynamic dispatch, no globals). All parameters/returns use engine-owned types only. A backend is one implementation of the native operations; `Platform<B>` owns it and is the only caller.

| Method | Signature | Failure contract |
|---|---|---|
| `backend_init` | `(mut b: Self) -> () fails { core.Error }` | Fails `PLATFORM_INIT_FAILED` (message includes underlying detail); a failing backend cleans up its own partial state before returning. |
| `backend_shutdown` | `(mut b: Self) -> () fails { core.Error }` | Best-effort release of backend state; may fail with backend-owned codes. Platform still transitions to Stopped and preserves the first error. |
| `backend_create_window` | `(mut b: Self, desc: WindowDesc) -> NativeWindowHandle fails { core.Error }` | Receives a validated `WindowDesc`; returns the native window identity. On failure leaves no native window and fails `WINDOW_CREATE_FAILED` (or `INVALID_ARGUMENT` for backend-side input checks). |
| `backend_destroy_window` | `(mut b: Self, native: NativeWindowHandle) -> () fails { core.Error }` | Destroys the native window for a live native handle; fails `INVALID_HANDLE` if the native identity is unknown/destroyed. |
| `backend_window_metrics` | `(mut b: Self, native: NativeWindowHandle) -> WindowMetrics fails { core.Error }` | Current metrics for a live native handle; may fail `INVALID_HANDLE`. Platform re-validates the metrics invariants. |
| `backend_pump_events` | `(mut b: Self, native: NativeWindowHandle) -> Vec<PlatformEvent> fails { core.Error }` | Non-blocking; returns queued events for a live native window in FIFO order and drains them. Fallible so backend errors can surface/inject (see deviations §8). |

The future SDL3 backend (BE-004/BE-005) will implement this trait; it is the only place where SDL types/FFI may appear (inside the platform backend module). `Platform` never touches SDL directly.

`NativeWindowHandle` is the only native token crossing the trait; it is platform-owned and opaque (u64 wrapper, see §6). The trait never accepts raw pointers or SDL types.

### 5.2 `Platform<B: PlatformBackend>` service

State: `PlatformState { Uninitialized, Initialized, Stopped, Failed }` with `PlatformState.as_str()` (`UNINITIALIZED`, `INITIALIZED`, `STOPPED`, `FAILED`).

| Method | Behavior |
|---|---|
| `Platform.new(move backend: B) -> Platform<B>` | Creates a service in `Uninitialized` state owning `backend`; no backend call. |
| `state() -> PlatformState`, `is_initialized() -> bool`, `window_count() -> u64` | Read-only state queries. |
| `backend() -> view B` | Read-only view of the owned backend (test/inspection only; no mutable access). |
| `initialize() -> () fails { core.Error }` | Allowed from `Uninitialized` or `Stopped` (explicit restart): calls `backend_init`; success → `Initialized`. From `Initialized` fails `PLATFORM_ALREADY_INITIALIZED` (`already_initialized_error`) without a backend call. From `Failed` fails `INVALID_STATE` (call `shutdown` first). Backend init failure preserves the first error unchanged, sets `Failed`, and calls no backend shutdown. |
| `shutdown() -> () fails { core.Error }` | From `Stopped`: idempotent no-op success. From `Uninitialized` or `Failed`: clears to `Stopped` with no backend call. From `Initialized`: destroys remaining live windows in reverse creation order, then calls `backend_shutdown`; best-effort (all remaining steps run even after a failure), always ends `Stopped` with zero live windows, frees every slot, and returns the first error unchanged. |
| `create_window(desc: WindowDesc) -> WindowHandle fails { core.Error }` | Requires `Initialized` (`INVALID_STATE` otherwise, no backend call). Validates `desc` (`INVALID_ARGUMENT` with field context, no backend call). Calls `backend_create_window`; only after success allocates a slot and registers the handle. Backend failure propagates with no slot/handle/table change. |
| `destroy_window(w: WindowHandle) -> () fails { core.Error }` | Requires `Initialized`. Stale/unknown/double-destroyed handles fail `INVALID_HANDLE` (`context.field = "window"`) without a backend call. Calls `backend_destroy_window` first; success removes the window entry (creation order of the rest preserved) and frees/bumps the slot. Backend failure leaves the window registered and the handle valid (caller may retry). |
| `window_metrics(w: WindowHandle) -> WindowMetrics fails { core.Error }` | Requires `Initialized`; validates handle (`INVALID_HANDLE`), asks the backend, then validates metrics invariants (`INVALID_ARGUMENT` field `logical_width`/`logical_height` if backend returns invalid metrics). |
| `pump_events(w: WindowHandle) -> Vec<PlatformEvent> fails { core.Error }` | Requires `Initialized`; validates handle (`INVALID_HANDLE`); drains and returns the backend's events for that window in FIFO order. Backend failure propagates. |
| `native_window_handle(w: WindowHandle) -> NativeWindowHandle fails { core.Error }` | Internal boundary accessor (defined in `internal.blood`); requires `Initialized` (`INVALID_STATE`) and a live handle (`INVALID_HANDLE`); returns the stored native identity. Renderer backend use only (§6). |

All window operations perform the state check before handle/argument checks, so calls before `initialize` or after `shutdown` return `INVALID_STATE` and never reach the backend.

### 5.3 Lifecycle and unwind order

- **Init failure:** `backend_init` fails → backend has already cleaned its own partial native state (proposal §7.4) → Platform state `Failed`, no backend shutdown call, original error returned unchanged. `Failed` is cleared only by `shutdown` (which calls no backend because init failed); `initialize` after that restart is allowed.
- **Create failure:** no slot is allocated and the handle table is unchanged; no leak.
- **Window destroy failure:** transactional (window remains live and valid; retry possible).
- **Shutdown (from Initialized):** live windows are destroyed in reverse creation order (newest first) through `backend_destroy_window`, then `backend_shutdown` is called once. Failures do not stop the sequence; the platform still ends `Stopped` with no live windows and returns the first error encountered in that order. Slots are released regardless of a backend destroy failure so no handle survives shutdown.
- **Re-initialize after shutdown:** state returns to `Initialized`; all old handles remain invalid (generation bumped / removed), slots are reused with bumped generations, native raw values come from the backend.

## 6. Internal boundary rule — `NativeWindowHandle`

`NativeWindowHandle` is an opaque `@repr(transparent)` wrapper over a private `u64` (Copy, Eq, Hash, Show). `NativeWindowHandle.to_raw_u64()` is the sole conversion for the SDL_GPU FFI layer. `Platform.native_window_handle(platform, window)` is the internal accessor returning it for a live window.

- **Allowed users:** platform native internals and `engine/renderer/sdl_gpu/` only (to claim the window/swapchain with SDL_GPU). It is **never** re-exported from the public platform API, renderer API, runtime, input, gameplay, editor or CLI.
- **Lifetime:** valid only while the source `WindowHandle` lives (`destroy_window`/`shutdown` invalidates it; after shutdown the accessor fails `INVALID_STATE`, after destroy/recreate it fails `INVALID_HANDLE` for the old handle). The renderer may retain it only for the attached surface's lifetime and must stop using it before `destroy_window` returns. With SDL3 it will carry the `SDL_Window` identity owned by platform; the exact FFI representation must be verified in BE-003/BE-006.
- **Placement deviation:** Blood 0.0.27 has one namespace per package (`pub` is package-boundary), and the workspace has a single `platform` member. The boundary type/accessor therefore live in the designated file `engine/platform/internal.blood` inside package `platform` rather than a nested `engine/platform/internal/` package. Enforcement today is placement + review; an automated import/lint check is tracked for BE-009 (per the boundary proposal §1).
- Tests in the package construct `NativeWindowHandle` values directly only to verify the test backend/accessor; no native addresses are real.

## 7. `TestPlatformBackend` (deterministic test double)

`TestPlatformBackend` is a **test double, not a real backend**: it performs no SDL/OS/FFI calls, creates no windows/displays/gamepads/audio devices, and its native handle values are synthetic numbers. The real SDL3 backend remains BE-004/BE-005.

Scripting model (configure on the backend value before `Platform.new(move backend)`; the platform exposes only a read-only `backend()` view afterwards):

| Control | Behavior |
|---|---|
| `TestPlatformBackend.new()` | Empty call log, FIFO queues empty, no failures, next native raw `1`. |
| `set_next_native_raw(raw: u64)` | Sets the raw value of the next created native window. Each successful `backend_create_window` consumes the current value and increments by 1. Failed creates consume nothing (the failure check happens before assignment). |
| `queue_event(native_raw: u64, event: PlatformEvent)` | Appends `event` to the FIFO queue for native window `native_raw`. `backend_pump_events` returns and drains that window's queue in FIFO order; other windows' queues are untouched. Failed pump calls leave the queue intact. |
| `set_metrics(native_raw: u64, metrics: WindowMetrics)` | Sets the current metrics snapshot for that native window. |
| `push_metrics(native_raw: u64, metrics: WindowMetrics)` | Queues a metrics change that becomes current after the next `backend_window_metrics` call returns the prior current snapshot. `set(initial)` + `push(minimized)` + `push(restored)` yields call results `initial, minimized, restored, restored, ...` (models resize → minimize via zero pixel dims → restore). Default snapshot when unset: `1x1` logical and `1x1` pixel. |
| `fail_at(op: BackendOp, call_index: u64, code: core.ErrorCode, message: str)` | Makes the `call_index`-th (0-based) attempted call of `op` fail with `core.Error.new(code, message)` (no context/suggestion). Attempted calls (including failing ones) are counted per operation. First matching rule wins. `BackendOp` = `Init`, `Shutdown`, `CreateWindow`, `DestroyWindow`, `WindowMetrics`, `PumpEvents`. |
| `calls: Vec<str>` (public field) | Recorded call log, one summary per attempted backend call in order: `init`, `shutdown`, `create_window:<width>x<height>`, `destroy_window:<raw>`, `window_metrics:<raw>`, `pump_events:<raw>`. Failed attempts are logged too. Read via `platform.backend()` view (e.g. clone the Vec and join). |

Test backend failure behavior: `backend_destroy_window` does not track live native handles itself (Platform owns handle validity; the backend just records/injects/destroys); `backend_pump_events` returns an empty Vec for a window with no queued events; `backend_create_window` does not validate `WindowDesc` (Platform validates before calling). Failure injection covers all six backend operations, including `pump_events` (see deviations §8).

## 8. Implemented vs deferred, deviations and additions

| Area | Status |
|---|---|
| Window handle, slot table, descriptor/metrics validation, normalized events/input enums, error helpers, internal boundary wrapper | **Implemented (pure, VM-tested)** |
| `PlatformBackend` trait, `Platform<B>` service (init/shutdown/window registration/metrics/pump/state/unwind), `TestPlatformBackend` | **Implemented (pure, VM-tested)** |
| `Platform.native_window_handle` internal accessor | **Implemented** (returns the backend-provided native wrapper for live windows) |
| Real SDL3 backend (`PlatformBackend` impl: SDL init/shutdown, windows, event/gamepad translation), FFI/native linking, SDL_GPU interop | **Deferred** (BE-003/BE-004/BE-005/BE-006; blocked) |
| Text/IME input, minimized/restored events, display enumeration, clipboard, drag-and-drop | **Deferred** (proposal non-goals) |

Deviations and additions vs. the boundary proposal:

- **Single package / namespace:** internal boundary type and accessor live in `engine/platform/internal.blood` (`namespace platform`) instead of a nested `engine/platform/internal/` namespace (§6).
- **Single-instance singleton not process-global:** the proposal's "one live `Platform` per process" is a runtime/SDL-backend policy. `Platform<B>` enforces per-instance state (`PLATFORM_ALREADY_INITIALIZED` on double initialize of the same instance); the future SDL3 backend must enforce the process-wide singleton (e.g. its `backend_init` fails `PLATFORM_ALREADY_INITIALIZED` if SDL is already initialized by another live platform). Pure tests do not use globals.
- **`PlatformState` has four states** (`Uninitialized`, `Initialized`, `Stopped`, `Failed`); no `Running` phase (platform has no run/step phase; runtime owns the loop).
- **`backend_pump_events` / `Platform.pump_events` are fallible** (`fails { core.Error }`) whereas the proposal assumed infallible polling. This lets backend failures surface and be failure-injected in tests; the SDL3 backend is expected to succeed in normal operation.
- **Test backend metrics scripting:** `push_metrics` applies queued changes after returning the current snapshot (since the platform exposes only a read-only backend view, tests pre-script metrics sequences before creating the platform).
- **Added pure helpers:** `WindowHandle.new`, `WindowSlots`, `WindowDesc.validate`, `WindowMetrics.new/validate/is_minimized`, `GamepadId.new/index`, error helper constructors, `Platform.new/state/is_initialized/window_count/backend`, `PlatformState.as_str`, `BackendOp`.
- **`WindowResized` payload:** pixel extents only (approved boundary §6); logical extents via `WindowMetrics`.
- **Minimized/restored and text input events:** not modeled (proposal non-goals; zero pixel extents signal minimized).
- **No stable string names on input enums:** variant names are documented stable identifiers; `as_str()` can be added additively.

## 9. Verification

Run from the repository root with the E:-only environment from `AGENTS.md`:

- `blood check` — typecheck.
- `blood lint` — 0 findings expected.
- `blood test --engine vm -k platform.` — pure VM tests (18): handles/slot table, descriptors/metrics, error helpers, enums/events, `NativeWindowHandle`, service init/create/destroy/shutdown order, lifecycle state rules, invalid descriptors and create failure without slot leak, metrics resize/minimize/restore and backend invariant violations, transactional destroy failure, FIFO event pumping/draining/pump failure, init failure/Failed state, best-effort shutdown order and first-error preservation, deterministic repeated runs.

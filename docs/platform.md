# Platform Layer — Types and Contract

- **Owner:** Agent 1 (`blood-platform`) — `engine/platform/`.
- **Status:** Pure platform type/contract slice implemented and VM-tested (BE-004/BE-005 pre-work). SDL3 bindings, window creation and event polling are **not implemented** (native toolchain and SDL3 are blocked; see `docs/setup.md`). No placeholder implementation reports success.
- **Package:** `engine/platform/` — Blood package `platform`, namespace `platform`, depends only on `core`.
- **Related:** `docs/proposals/platform_graphics_boundary.md` §3–§5, `docs/contracts/m0_spike_contract.md` §2/§6/§8, `ADR/0001`, `ADR/0003` (typed handles, errors), `ADR/0004` (coordinates and data conventions), `docs/setup.md`.

## 1. Scope

Implemented (pure, headless, no SDL/OS/FFI calls):

- Engine-owned window handle (`WindowHandle`), descriptor (`WindowDesc`), metrics (`WindowMetrics`) and a pure handle-slot table (`WindowSlots`).
- Normalized event model (`PlatformEvent`) and input enums (`KeyCode`, `MouseButton`, `GamepadId`, `GamepadButton`, `GamepadAxis`) with no SDL constants.
- Internal native-window boundary wrapper (`NativeWindowHandle`) with a single raw-u64 conversion.
- Actionable platform error constructors mapped to approved `core.ErrorCode` variants.
- `engine/platform/platform_tests.blood` covering handles, metrics, events and error helpers.

Not implemented (deferred): `Platform` lifecycle and window/event calls (`init`, `shutdown`, `create_window`, `destroy_window`, `window_metrics`, `pump_events`), SDL3 FFI/event translation, `native_window_handle(platform, window)`, and any real native window/GPU interop. See §7.

## 2. Files

| File | Contents |
|---|---|
| `lib.blood` | `PACKAGE_VERSION`. |
| `handle.blood` | `WindowHandle` (`new`, `index`, `generation`), `WindowSlots` (`new`, `create`, `is_alive`, `destroy`, `len`). |
| `window.blood` | `WindowDesc` (`validate`), `WindowMetrics` (`new`, `validate`, `is_minimized`). |
| `events.blood` | `KeyCode`, `MouseButton`, `GamepadId` (`new`, `index`), `GamepadButton`, `GamepadAxis`, `PlatformEvent`. |
| `errors.blood` | `init_failed_error`, `already_initialized_error`, `window_create_failed_error`, `invalid_handle_error`. |
| `internal.blood` | `NativeWindowHandle` (`to_raw_u64`) — internal boundary type, see §6. |
| `platform_tests.blood` | VM tests for the above. |

## 3. Handles, windows and metrics

### 3.1 `WindowHandle`

Engine-owned, copyable value type made of a slot `index` and `generation` (`u32` each), same shape as `core.Handle<T>` and ECS `Entity`. Equality/hash/order-free identity compare both fields; there are no raw pointers or native values.

- A handle is **valid** only while its slot is alive and keeps the same generation (tracked by `WindowSlots` now; by the future `Platform` window registry in BE-005).
- Stale, unknown, out-of-range or double-destroyed handles fail with `INVALID_HANDLE` (`context.field = "window"`) and never resolve to a native window.
- `WindowHandle.new(index, generation)` exists for tests/future internal construction; application code uses handles returned by `WindowSlots.create` / `Platform.create_window`.

### 3.2 `WindowSlots` (pure handle table)

Pure index+generation slot table with no native resources, expected to back the BE-005 window registry:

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

## 5. Errors

Platform code uses approved `core.ErrorCode` variants only (never ad-hoc strings):

| Code (`as_str`) | Helper | Raised when |
|---|---|---|
| `PLATFORM_INIT_FAILED` | `init_failed_error(detail)` | Platform/SDL init fails; message includes `detail`. |
| `PLATFORM_ALREADY_INITIALIZED` | `already_initialized_error()` | A second live `Platform` init in the same process. |
| `WINDOW_CREATE_FAILED` | `window_create_failed_error(detail)` | Window creation fails; message includes `detail`. |
| `INVALID_HANDLE` | `invalid_handle_error(detail)` | Stale/unknown/destroyed window handle; sets `context.field = "window"`. |
| `INVALID_ARGUMENT` | (from `WindowDesc`/`WindowMetrics` validation) | Zero logical width/height; sets `context.field`. |

Each helper sets a non-empty message and an actionable `suggestion`. The future SDL3 backend (BE-004/BE-005) should use these helpers so codes/messages stay consistent.

## 6. Internal boundary rule — `NativeWindowHandle`

`NativeWindowHandle` is an opaque `@repr(transparent)` wrapper over a private `u64` (Copy, Eq, Hash, Show). `NativeWindowHandle.to_raw_u64()` is the sole conversion for the SDL_GPU FFI layer.

- **Allowed users:** platform native internals and `engine/renderer/sdl_gpu/` only (to claim the window/swapchain with SDL_GPU). It is **never** re-exported from the public platform API, renderer API, runtime, input, gameplay, editor or CLI.
- **Lifetime:** derived from a live `WindowHandle`; valid only while that window lives (`destroy_window`/`shutdown` invalidates it). The renderer may retain it only for the attached surface's lifetime and must stop using it before `destroy_window` returns. With SDL3 it will carry the `SDL_Window` identity owned by platform; the exact FFI representation must be verified in BE-003/BE-006.
- **Placement deviation:** Blood 0.0.27 has one namespace per package (`pub` is package-boundary), and the workspace has a single `platform` member. The boundary type therefore lives in the designated file `engine/platform/internal.blood` inside package `platform` rather than a nested `engine/platform/internal/` package. Enforcement today is placement + review; an automated import/lint check is tracked for BE-009 (per the boundary proposal §1).
- The `native_window_handle(platform, window) -> NativeWindowHandle fails { core.Error }` accessor (which validates the handle and returns `INVALID_HANDLE` for stale windows) is deferred with `Platform` (BE-004/BE-005). Nothing outside the package can currently construct a `NativeWindowHandle` field value, but the type is `pub` for the future `sdl_gpu` dependency.

## 7. Implemented vs deferred

| Area | Status |
|---|---|
| Window handle, slot table, descriptor/metrics validation, normalized events/input enums, error helpers, internal boundary wrapper | **Implemented (pure, VM-tested)** |
| `Platform` lifecycle type and calls: `init`, `shutdown`, `create_window`, `destroy_window`, `window_metrics`, `pump_events` | **Deferred** (BE-004/BE-005; SDL3/native blocked) |
| SDL3 FFI bindings, window registry with native windows, event translation from SDL events/gamepads | **Deferred** (BE-003/BE-004/BE-005) |
| `native_window_handle(platform, window)` accessor and real SDL_GPU window interop | **Deferred** (BE-003/BE-005/BE-006) |
| Text/IME input, minimized/restored events, display enumeration, clipboard, drag-and-drop | **Deferred** (proposal non-goals) |

No `Platform` struct or methods are stubbed; the pure contract types are complete enough for input/runtime work to import, and a future implementation must not report success without real native behavior. Headless paths never initialize SDL or any platform state.

## 8. Deviations and additions vs. the boundary proposal

- **Single package / namespace:** internal boundary lives in `engine/platform/internal.blood` (`namespace platform`) instead of a nested `engine/platform/internal/` namespace (§6).
- **Added pure helpers (not in proposal drafts):** `WindowHandle.new`, `WindowSlots` (`new/create/is_alive/destroy/len`), `WindowDesc.validate`, `WindowMetrics.new/validate/is_minimized`, `GamepadId.new/index`, and the error helper constructors in §5. `Platform` lifecycle type/functions are intentionally omitted rather than stubbed.
- **`WindowResized` payload:** carries drawable pixel extents only (`window`, `pixel_width`, `pixel_height`), matching the approved boundary decision (`WindowResized` pixel extents) and proposal §4; logical extents are available through `WindowMetrics`/`window_metrics`. No duplicate logical fields were added to the event.
- **Minimized/restored and text input events:** not present in the proposal's event enum or M0 scope; minimized is signalled by zero pixel extents (`WindowMetrics.is_minimized`, `WindowResized`).
- **Derives:** `NativeWindowHandle` adds `Eq`, `Hash`, `Show` alongside the proposed `Copy`; `PlatformEvent` keeps the proposed `Copy, Eq, Show`.
- **Slot reuse:** `WindowSlots` reuses the most recently freed slot (LIFO) deterministically.
- **No stable string names on input enums:** variant names are documented stable identifiers; `as_str()` can be added additively if a consumer needs it.

## 9. Verification

Run from the repository root with the E:-only environment from `AGENTS.md`:

- `blood check` — typecheck.
- `blood lint` — 0 findings expected.
- `blood test --engine vm -k platform.` — pure VM tests for handles, slot table, descriptors, metrics, error helpers, enums, event construction/equality/matching across all 12 variants, and `NativeWindowHandle`.

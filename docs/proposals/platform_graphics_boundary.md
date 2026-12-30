# Proposal: Platform ↔ Graphics Boundary (M0)

- **Status:** PROPOSED — for Agent 3 review and Agent 0 approval before BE-004/BE-005/BE-006 implementation.
- **Author:** Agent 1 (`blood-platform`), 2026-12-30.
- **Derived from:** `docs/contracts/m0_spike_contract.md` §2, `ADR/0001`, `ADR/0002`, `ADR/0003`, `IMPLEMENTATION_PLAN.md` §3.1/§4.3/§4.4.
- **Scope:** the minimal contract between `engine/platform/` (Agent 1) and `engine/renderer/` (Agent 3): initialization, window lifetime, native window access for SDL_GPU, normalized events, GPU device/swapchain association, resize, loop order, and shutdown/error unwind. No implementation is added by this proposal.
- **Verification status:**
  - The platform types/enums/events (`WindowHandle`, `WindowDesc`, `WindowMetrics`, `Platform`, `PlatformEvent`, input enums, `NativeWindowHandle`, platform method signatures) were syntax-checked with `blood check` (exit 0) in a throwaway E: temp package on Blood `0.0.27`, including an `extern service` + `ffi: Ffi { symbols: [...] }` declaration (typecheck only; no link). The probe used local stand-ins for `core.Error`/`core.ErrorCode`. The renderer seam signatures, loop snippet and table rows are not compiled (illustrative drafts).
  - **Everything involving real SDL3/SDL_GPU APIs, C ABI details, link behavior, or runtime behavior is UNVERIFIED.** SDL3 is not installed and native linking is blocked (`could not start clang.exe`); SDL3 API names below state design intent only and must be verified in BE-003/BE-004/BE-005/BE-006 against the pinned SDL3 version.
  - `WindowHandle` is shown as its own opaque index+generation struct to avoid an unverified type alias; it has the same shape as `core.Handle<T>` (`engine/core/handle.blood`) and may be unified with it if Agent 2/Agent 0 approve a tag-type mechanism.
  - Errors use `core.Error` (`engine/core/lib.blood`). This proposal needs new platform/renderer error codes added to `core.ErrorCode` (see §8); that change is owned by Agent 2 with Agent 0 approval.

## 1. No-SDL-leak rule (binding)

1. SDL3 types, headers, enums, constants, raw pointers and FFI declarations live **only** in `engine/platform/sdl3/`. Public platform API and every other module use engine-owned types (`WindowHandle`, `PlatformEvent`, `KeyCode`, ...).
2. SDL_GPU types, enums, raw pointers and FFI declarations live **only** in `engine/renderer/sdl_gpu/`. `engine/renderer/api/` and gameplay-facing renderer signatures use engine-owned renderer handles/types only.
3. The single native artifact crossing the module boundary is `NativeWindowHandle`, an opaque 64-bit wrapper in an internal platform boundary module (`engine/platform/internal/`, shown in §3). Only `engine/renderer/sdl_gpu/` may import it. It is **never** re-exported from the public platform API, the renderer API, runtime, input, gameplay, editor, CLI or docs-as-public-API. How strictly this is hidden depends on the physical Blood package layout decided in BE-001 (`pub` exposes an item to any dependent package; `priv` is limited to the file/namespace/package, so `priv` access to the boundary module is possible only if platform and `sdl_gpu` share a package). Otherwise it is enforced by module placement + review (and an automated lint/import check in BE-009 if practical).
4. No `SDL_*` identifier, SDL enum value, `SDL_Window*`, `SDL_Event`, `SDL_GPU*`, or Blood FFI pointer type may appear in signatures or fields outside the two backend directories above. Event fields use engine-owned `KeyCode`, `MouseButton`, `GamepadId`, `GamepadButton`, `GamepadAxis`; never SDL scancodes/keycodes/gamepad enums.
5. `engine/platform/` public API is safe to use from runtime/input/editor; `NativeWindowHandle` is not. Gameplay code never sees either SDL or native handles.

## 2. Module ownership and dependency direction

| Logical module | Owner | Contains | May depend on |
|---|---|---|---|
| `engine/platform/` (public) | Agent 1 | `Platform`, `WindowHandle`, `WindowDesc`, `WindowMetrics`, `PlatformEvent`, input enums | `engine/core` (`core.Error`, handles) |
| `engine/platform/internal/` | Agent 1 | `NativeWindowHandle`, `native_window_handle` boundary accessor | platform internals; consumed only by `sdl_gpu` |
| `engine/platform/sdl3/` (private) | Agent 1 | SDL3 `extern service` bindings, SDL init/shutdown, window registry, event translation, gamepad enumeration | platform public API, SDL3 native library |
| `engine/renderer/api/` | Agent 3 | Renderer/device/frame/resource API and typed handles (platform-free public API) | `engine/core`, `engine/math` |
| `engine/renderer/sdl_gpu/` | Agent 3 | SDL_GPU FFI, device, swapchain association, resize, frame submit/present | `engine/renderer/api/`, platform boundary accessor/types, SDL3/SDL_GPU |

Dependency direction follows `IMPLEMENTATION_PLAN.md` §3.1: platform never depends on renderer; renderer/backend may depend on platform types and the internal accessor; runtime composes both. Platform never calls renderer code; renderer never initializes SDL, creates/destroys windows, or pumps OS events.

## 3. Platform API (engine-owned; draft Blood 0.0.27 syntax)

Shown in one namespace for readability; actual files/namespaces follow BE-001.

```blood
namespace platform

// Same representation as core.Handle<T> (index + generation, ADR 0003).
@derive(Copy, Eq, Hash, Show)
pub struct WindowHandle {
    priv index: u32
    priv generation: u32
}

pub fn WindowHandle.index(h: WindowHandle) -> u32 { h.index }
pub fn WindowHandle.generation(h: WindowHandle) -> u32 { h.generation }

@derive(Eq, Show)
pub struct WindowDesc {
    pub title: str
    pub width: u32                 // logical window width in pixels, must be > 0
    pub height: u32                // logical window height in pixels, must be > 0
    pub resizable: bool = true
    pub high_dpi: bool = true      // pixel size may differ from logical size
}

@derive(Copy, Eq, Show)
pub struct WindowMetrics {
    pub logical_width: u32
    pub logical_height: u32
    pub pixel_width: u32           // drawable/swapchain size; 0 when minimized
    pub pixel_height: u32
}

// Opaque, move-only platform instance. Owns SDL initialization and all windows.
// At most one live Platform per process (documented singleton; see §5).
pub struct Platform {
    // priv fields owned by platform/sdl3; not exposed
}

pub fn Platform.init() -> Platform fails { core.Error }
pub fn Platform.create_window(mut p: Platform, desc: WindowDesc) -> WindowHandle fails { core.Error }
pub fn Platform.destroy_window(mut p: Platform, w: WindowHandle) fails { core.Error }
pub fn Platform.window_metrics(p: Platform, w: WindowHandle) -> WindowMetrics fails { core.Error }
pub fn Platform.pump_events(mut p: Platform, mut out: Vec<PlatformEvent>)
pub fn Platform.shutdown(move p: Platform)
```

Notes:

- **`Platform.init`** initializes SDL video + events (+ gamepad subsystem, needed for BE-005/BE-082). It fails with `PLATFORM_INIT_FAILED` (message includes the underlying SDL error text and suggested check) and cleans up any partial SDL initialization before returning; a second live init fails with `PLATFORM_ALREADY_INITIALIZED`.
- **`create_window`** validates `desc` (`width == 0` or `height == 0` → `INVALID_ARGUMENT`), creates the SDL window hidden or shown per implementation detail (not part of the boundary), registers a handle slot, and returns the handle. On SDL failure it leaves no window/handle and fails with `WINDOW_CREATE_FAILED` (message includes SDL error text).
- **`destroy_window`** validates the handle (stale/double-destroyed/never-issued → `INVALID_HANDLE`), destroys the SDL window, increments the slot generation, and frees the slot for reuse. The caller must have detached any renderer surface first (§7).
- **`window_metrics`** validates the handle (`INVALID_HANDLE`), returns logical size and drawable pixel size. `pixel_width`/`pixel_height` are the values the renderer uses for swapchain/viewport sizing; `logical_*` are for UI/input mapping. Minimized windows report `pixel_width == 0 || pixel_height == 0`.
- **`pump_events`** is non-blocking, clears `out`, and appends translated events in OS-queue order. It never calls renderer code. Infallible unless the pinned SDL3 event API proves to have a failure path (reopen if so).
- **`destroy`/shutdown:** `shutdown(move p: Platform)` consumes the platform, destroys any still-registered windows in reverse creation order as a safety net (normal code must destroy windows first), and calls SDL quit. Because the parameter is `move`, use after shutdown is prevented by Blood's move checking for non-Copy types. Whether `Platform` should be a `linear struct` (must be consumed exactly once; lint suggested this for move-only intent) is an implementation question for BE-003/BE-004.

### 3.1 Internal boundary accessor (only `engine/renderer/sdl_gpu/` may import)

```blood
namespace platform.internal

// Opaque, platform-owned window identity accepted by SDL_GPU's window/swapchain calls.
// With SDL3 + SDL_GPU this carries the SDL_Window handle owned by platform; the exact
// FFI representation must be verified in BE-003/BE-006. Never construct or dereference
// outside platform/sdl3 and renderer/sdl_gpu.
@derive(Copy)
@repr(transparent)
pub struct NativeWindowHandle {
    priv raw: u64
}

// Fails with INVALID_HANDLE if `w` is stale/destroyed. Non-null while valid.
pub fn native_window_handle(p: Platform, w: WindowHandle) -> NativeWindowHandle fails { core.Error }

// Sole conversion for the SDL_GPU FFI layer (renderer/sdl_gpu). Internal; not public API.
pub fn NativeWindowHandle.to_raw_u64(h: NativeWindowHandle) -> u64 { h.raw }
```

Lifetime: `NativeWindowHandle` is derived from a live `WindowHandle` and is valid only while that window lives (`destroy_window` or `shutdown` invalidates it). The renderer may hold it only for the lifetime of the attached surface and must stop using it before `destroy_window` returns. Platform never stores or inspects renderer/GPU state.

## 4. Normalized event types (engine-owned)

```blood
@derive(Copy, Eq, Hash, Show)
pub enum KeyCode {
    Unknown,
    A, B, C, D, E, F, G, H, I, J, K, L, M,
    N, O, P, Q, R, S, T, U, V, W, X, Y, Z,
    Digit0, Digit1, Digit2, Digit3, Digit4, Digit5, Digit6, Digit7, Digit8, Digit9,
    Escape, Enter, Tab, Backspace, Space, Minus, Equals,
    LeftBracket, RightBracket, Backslash, Semicolon, Apostrophe, Grave,
    Comma, Period, Slash, CapsLock,
    Left, Right, Up, Down, Home, End, PageUp, PageDown, Insert, Delete,
    LeftShift, RightShift, LeftCtrl, RightCtrl, LeftAlt, RightAlt, LeftMeta, RightMeta,
    F1, F2, F3, F4, F5, F6, F7, F8, F9, F10, F11, F12
    // Extended additively as needed (numpad, media keys); values are engine-stable,
    // never numeric SDL constants.
}

@derive(Copy, Eq, Hash, Show)
pub enum MouseButton { Left, Middle, Right, X1, X2, Unknown }

@derive(Copy, Eq, Hash, Show)
pub struct GamepadId { priv index: u32 }   // platform-assigned slot; stable until disconnect

@derive(Copy, Eq, Hash, Show)
pub enum GamepadButton {
    South, East, West, North, Back, Guide, Start,
    LeftStick, RightStick, LeftShoulder, RightShoulder,
    DpadUp, DpadDown, DpadLeft, DpadRight
}

@derive(Copy, Eq, Hash, Show)
pub enum GamepadAxis {
    LeftX, LeftY, RightX, RightY, LeftTrigger, RightTrigger
}

@derive(Copy, Eq, Show)
pub enum PlatformEvent {
    QuitRequested,                                                        // app-level OS quit
    WindowCloseRequested { window: WindowHandle },                        // user/OS asked to close a window
    WindowResized { window: WindowHandle, pixel_width: u32, pixel_height: u32 },
    WindowFocusChanged { window: WindowHandle, focused: bool },
    KeyChanged { key: KeyCode, pressed: bool, repeat: bool },
    MouseMoved { x: f32, y: f32, dx: f32, dy: f32 },
    MouseButtonChanged { button: MouseButton, pressed: bool, x: f32, y: f32 },
    MouseWheel { delta_x: f32, delta_y: f32 },
    GamepadConnected { pad: GamepadId },
    GamepadDisconnected { pad: GamepadId },
    GamepadButtonChanged { pad: GamepadId, button: GamepadButton, pressed: bool },
    GamepadAxisMoved { pad: GamepadId, axis: GamepadAxis, value: f32 }
}
```

Normalization rules (platform/sdl3 owns translation; input/runtime consumes only these types):

- **Keyboard:** `KeyCode` is physical/layout-independent, mapped from SDL scancodes, not SDL keycodes. `pressed = true` on press and auto-repeat (`repeat = true` only for auto-repeat presses); `pressed = false` on release. Text/IME input is out of M0 scope (extend event enum additively later for editor/UI).
- **Mouse:** `x`/`y` are window-relative logical pixels, origin top-left, +X right, +Y down (ADR 0004 screen convention). `dx`/`dy` are relative motion. Wheel deltas are engine-defined steps in the same convention on all platforms (document sign in `platform` module docs; positive `delta_y` = wheel up/away from user). Button events carry cursor position.
- **Gamepad:** `GamepadId` is assigned on `GamepadConnected` and invalid after `GamepadDisconnected`; input layer clears held state for that pad. Sticks are `[-1.0, 1.0]`, triggers `[0.0, 1.0]`. Engine-owned mappings (positional `South/East/...`), never SDL labels. Deadzones/action mapping belong to Agent 4's input layer, not platform.
- **Window close/quit:** a close request is reported as `WindowCloseRequested` (or `QuitRequested` for an OS-wide quit); platform never destroys a window implicitly and never decides to exit. Runtime decides and runs the shutdown sequence.
- **Resize:** `WindowResized` reports the new drawable pixel size (`pixel_width`/`pixel_height`, same values as `window_metrics`). Minimized windows may report `0` in either/both dimensions.
- **Focus:** `WindowFocusChanged` reports gain/loss; on focus loss the input layer (Agent 4) clears held key/button state (platform only reports).
- **Ordinary lifetime:** translation must be deterministic and testable without a display where practical; event polling never blocks.

## 5. Ownership, lifetime and failure rules

| Resource | Owner | Creation | Valid until | Invalid/stale behavior |
|---|---|---|---|---|
| SDL library state | `Platform` (Agent 1) | `Platform.init` | `Platform.shutdown` | One live `Platform` per process; second `init` → `PLATFORM_ALREADY_INITIALIZED`; partial init cleaned internally. |
| Window (`WindowHandle` + SDL window) | `Platform` (Agent 1) | `Platform.create_window` | `Platform.destroy_window` | Stale/unknown/double-destroyed handle → `INVALID_HANDLE`, no native call. |
| `NativeWindowHandle` | Borrowed view of a live window | `native_window_handle` | `destroy_window`/`shutdown` | `INVALID_HANDLE` on stale window; renderer must not retain past detach. |
| GPU device | Renderer (Agent 3) | `create_gpu_device` | `GpuDevice.destroy` | Renderer-owned errors/handles; platform never touches it. |
| Swapchain/surface binding | Renderer (Agent 3) | `attach_window` | `detach` (before window destroy) | Renderer-owned surface handle; stale use rejected by renderer API. |
| Event list | Caller (runtime) | `Vec<PlatformEvent>` passed to `pump_events` | n/a | Platform clears and refills; caller owns memory. |

- **Single loop:** the loop is owned by runtime (or the M0 smoke harness until runtime exists), never by a library. Platform pumps events; renderer presents frames. Renderer never blocks on OS events, never creates/destroys windows, never pumps events. Platform never calls renderer.
- **Main thread:** all `Platform` calls and all SDL_GPU device/swapchain/present calls happen on the main thread for Alpha (SDL video requires it on some platforms; renderer must not spawn worker calls to device/swapchain).
- **Headless:** headless runtime never calls `Platform.init`, `create_window`, or any GPU device call; it uses the NullRenderer (Agent 3, BE-018). Pure platform types and handle logic must not initialize SDL at import/static-init time. No hidden global initialization.

## 6. Renderer seam (Agent 3 owns names/signatures; semantics required by this boundary)

The full device/frame/resource API is Agent 3's `renderer_contract`; the following are the **minimum boundary hooks** Agent 1/runtime need, shown as draft Blood signatures for review (exact names/types to be reconciled with `docs/proposals/renderer_contract.md`):

```blood
// Draft only — renderer-owned; platform does not define GPU resource APIs.

// Creates the GPU device. No window/platform argument; backend selection belongs to
// the renderer/runtime. Platform is not involved beyond SDL video being initialized.
pub fn create_gpu_device(desc: GpuDeviceDesc) -> GpuDevice fails { core.Error }

// Claims the platform window for the GPU device and associates the swapchain
// (SDL_GPU: claim window; choose engine-owned present mode/format; record initial extent).
// `sdl_gpu` calls platform.internal.native_window_handle + Platform.window_metrics once here.
// May fail; on failure it releases any partial claim/window association before returning.
pub fn GpuDevice.attach_window(mut d: GpuDevice, platform: Platform, window: WindowHandle) -> GpuSurface fails { core.Error }

// Tells the renderer the latest drawable pixel size (from WindowResized/window_metrics).
// Records the new extent; renderer owns swapchain recreation and viewport updates on the
// next frame acquire. 0 in either dimension means minimized: frame acquire skips rendering.
pub fn GpuSurface.notify_resized(mut s: GpuSurface, pixel_width: u32, pixel_height: u32)

// Wait for GPU idle, destroy swapchain-associated resources, release the window from the
// GPU device. Must complete before Platform.destroy_window. Best-effort cleanup on error.
pub fn GpuSurface.detach(move s: GpuSurface) fails { core.Error }

// Wait for GPU idle, destroy any remaining GPU resources, destroy the GPU device.
// Must be called after surface detach and before Platform.destroy_window / shutdown.
pub fn GpuDevice.destroy(move d: GpuDevice)
```

Frame lifecycle stays Agent 3's `renderer_api` (ADR 0002: begin frame → encode passes/commands → submit → present). Boundary constraints on it:

- `begin_frame`/acquire must be non-blocking with respect to OS events. A minimized/zero-size window or an out-of-date swapchain yields a **non-fatal skipped frame** (no encode/present), not an error; `attach`/acquire failures that are real errors must be distinguishable from skip.
- The renderer reacts to resize only through `notify_resized` (or by consuming the extent the runtime passes it). It does not call platform event APIs.
- All renderer errors surface as `core.Error` (or the approved core error type) with stable codes; platform errors propagated through `attach_window` keep their code (e.g., `INVALID_HANDLE`).

## 7. Call sequence

### 7.1 Initialization (acquisition order)

1. `Platform.init()` — SDL video/events/gamepad.
2. `Platform.create_window(desc)` — window + `WindowHandle`.
3. `create_gpu_device(desc)` — GPU device (renderer).
4. `GpuDevice.attach_window(platform, window)` — swapchain association (renderer consumes `NativeWindowHandle` + initial `WindowMetrics`).
5. Loop (§7.2).

### 7.2 Frame loop (single loop, runtime-owned; draft shape)

```blood
// Illustrative only; not compiled or implemented. Loop driver = runtime / M0 harness.
let platform = Platform.init()?
let window = platform.create_window(WindowDesc { title: "BloodEngine", width: 1280, height: 720 })?
let device = create_gpu_device(GpuDeviceDesc { /* renderer-owned fields */ })?
let surface = device.attach_window(platform, window)?

let events: Vec<PlatformEvent> = Vec.new()
let mut running = true
while running {
    platform.pump_events(mut events)
    for ev in events {
        match ev {
            PlatformEvent.QuitRequested => running = false,
            PlatformEvent.WindowCloseRequested { .. } => running = false,
            PlatformEvent.WindowResized { pixel_width, pixel_height, .. } =>
                surface.notify_resized(pixel_width, pixel_height),
            _ => { /* forward to input layer (Agent 4) */ }
        }
    }
    if !running { break }

    // Runtime fixed-step simulation / updates happen here (Agent 4). Rendering is
    // variable-rate and separate.

    // Renderer frame using Agent 3's frame API:
    //   begin/acquire (may skip when minimized/out-of-date) -> encode passes/commands
    //   -> submit -> present. Renderer never pumps OS events.
}
// Ordered teardown: §7.3
```

Per-frame order: **pump platform events → handle close/quit/resize/focus → runtime update → renderer acquire/encode/submit/present → repeat.** If the loop exits, teardown begins immediately; no further `pump_events` calls.

### 7.3 Normal shutdown (fixed order — M0 contract §2)

1. Loop stops calling `pump_events` (platform stops being polled).
2. Renderer waits for GPU idle → destroys swapchain/surface-bound resources and GPU resources → releases the window from the GPU device (`GpuSurface.detach`) → destroys the GPU device (`GpuDevice.destroy`).
3. Platform destroys the window (`Platform.destroy_window(window)` → SDL window destruction).
4. Platform shuts down (`Platform.shutdown(move platform)` → SDL quit). Last call; consumes `Platform`.

No renderer call, window destruction, or SDL quit may be reordered across these steps. The normal path must leave no live windows when `Platform.shutdown` runs (its reverse-destroy is a safety net only).

### 7.4 Initialization-failure unwind (reverse order of completed steps)

| Failed step | Live state to unwind (in this order) | Notes |
|---|---|---|
| `Platform.init` | none (init cleans partial SDL state internally) | Return `PLATFORM_INIT_FAILED` with SDL message. |
| `create_window` | `Platform.shutdown` | `create_window` leaves no window on failure; return `WINDOW_CREATE_FAILED`. |
| `create_gpu_device` | `Platform.destroy_window` → `Platform.shutdown` | Renderer cleans partial device internally; return renderer error. |
| `attach_window` | `GpuDevice.destroy` → `Platform.destroy_window` → `Platform.shutdown` | Renderer releases any partial claim/window association before returning; return original error (platform error code preserved if stale/invalid window). |
| Fatal error during loop (e.g., device loss / present failure) | Stop pumping events → best-effort renderer teardown (idle, destroy resources, detach, destroy device) → `destroy_window` → `shutdown` | Preserve and return the original error; cleanup errors are secondary (logged/collected, never mask the first error). No automatic device recovery in M0/Alpha; loop exits. |

Rules: each module cleans up its own partial native state before returning an error; runtime owns cross-module unwind order. Error paths get the same leak-free guarantees as success; tests for each row are required in BE-004/BE-005/BE-006 (failure injection/mocked boundary where a real failure cannot be forced).

## 8. Error codes (proposed additions to `core.ErrorCode`)

`engine/core/lib.blood` currently defines `ErrorCode` without platform/renderer codes. Proposed additions (UPPER_SNAKE `as_str`, Agent 2 owns the file; Agent 0 approval required):

| Code | Owner | Raised when |
|---|---|---|
| `PLATFORM_INIT_FAILED` | Platform | SDL_Init fails; message includes SDL error text + remediation hint. |
| `PLATFORM_ALREADY_INITIALIZED` | Platform | A second `Platform.init` while one `Platform` is live in the process. |
| `WINDOW_CREATE_FAILED` | Platform | SDL window creation fails (message includes SDL error text). |
| `INVALID_HANDLE` (existing) | Platform/Core | Stale, unknown or double-destroyed `WindowHandle`/surface/device handle. |
| `INVALID_ARGUMENT` (existing) | Platform/Core | Invalid `WindowDesc` (zero width/height). |
| Renderer codes | Renderer (Agent 3) | Device creation failure, swapchain claim/attach failure, fatal frame/present/device-loss; Agent 3's proposal defines names/codes. Frame skip on minimized/out-of-date swapchain is **not** an error. |

## 9. Open questions for Agent 3 (review) and Agent 0 (approval)

1. **Renderer seam naming/shape:** reconcile `create_gpu_device` / `attach_window` / `notify_resized` / `detach` / `destroy` with `docs/proposals/renderer_contract.md` (e.g., whether attach is on `GpuDevice`, a renderer facade, or a surface factory; whether `GpuSurface` is a typed handle from `renderer/api`). Semantics in §6/§7 are what Agent 1 needs.
2. **Swapchain recreation on resize:** does the pinned SDL3 automatically resize the swapchain on acquire, or must `sdl_gpu` recreate/reconfigure it (e.g., via `SDL_SetGPUSwapchainParameters`/release+reclaim)? Proposal: runtime pushes the new pixel extent via `notify_resized`; renderer owns the response; verify exact SDL3 behavior in BE-006. Confirm runtime never passes old extents.
3. **Minimized / zero-size / out-of-date frames:** confirm the non-fatal "frame skipped" representation in the renderer API and that the loop keeps pumping events while minimized (no busy render, no error dialog).
4. **Device loss / fatal present errors:** error codes and shape; proposal is stop-loop + ordered unwind, no recovery in M0/Alpha. Confirm whether any error should be recoverable/skippable.
5. **Present mode / VSync / format config:** engine-owned present-mode enum in renderer descriptor (default VSync/FIFO), backend validates support against the pinned SDL3; platform not involved. Confirm names and default.
6. **Single-window assumption:** platform handles support multiple windows, but does the M0/Alpha renderer assume one surface/window per device? Proposal: single main window/surface for M0 and Alpha; do not expose multi-window in gameplay APIs.
7. **SDL_GPU preconditions:** does creating the SDL_GPU device require SDL hints/properties or specific SDL_Init flags that platform must set during `Platform.init`? If `sdl_gpu` sets them itself, confirm no platform coupling is needed. Verify in BE-006.
8. **FFI handle representation:** confirm `NativeWindowHandle.to_raw_u64()` works for the SDL_GPU FFI layer in Blood 0.0.27 (direct `extern service` signature expecting the SDL window pointer), and whether any C shim is needed (BE-003/BE-006); if the FFI needs a different wrapper shape, change only the internal boundary module.
9. **Error code additions:** approve platform codes in §8 and Agent 3's renderer codes; decide whether `core.ErrorCode` grows now (BE-014) or platform/renderer use a namespaced code type.
10. **Loop driver for M0:** confirm the BE-005/BE-006 smoke app's loop lives in an owned smoke/example module (Agent 1/3) until Agent 4's runtime loop (BE-011/BE-029/BE-019) replaces it, using only the public boundary calls in §7.
11. **HiDPI:** confirm renderer consumes `pixel_width`/`pixel_height` only (swapchain/viewport) and input/UI uses logical coordinates (with a documented scale factor if needed).
12. **`Platform` move-only strength:** should `Platform` be a `linear struct` (must be consumed exactly once) once BE-003 verifies Blood linear semantics with `fails`/`defer`, or stay affine with `shutdown(move)` and lint-enforced move-only? This affects runtime teardown ergonomics.
13. **`Platform.pump_events` fallibility:** assumed infallible. Confirm the pinned SDL3 event API has no failure result that should be reported as an error.

## 10. Verification plan (once prerequisites exist)

- **BE-003:** compile/link/run an `extern service` probe against SDL3 or libc; verify handle/`@repr(transparent)`/raw-pointer conventions and whether direct FFI suffices (no shim).
- **BE-004:** `Platform.init`/`shutdown` clean lifecycle + failure diagnostics; no SDL init at import time.
- **BE-005:** window creation/destruction; stale/double-destroy handle rejection; event normalization for keyboard/mouse/gamepad/window-close/resize/focus; close request exits loop cleanly.
- **BE-006:** GPU device creation/destruction; `attach_window` + swapchain claim; resize/minimize handling; normal and init-failure shutdown order (assert call order with test seams/logging); no SDL types outside the two backend directories (grep/review check).
- **Headless:** pure-logic and NullRenderer tests never call `Platform.init` or create a GPU device; no display/GPU/audio requirement.

## 11. Non-goals / deferred

- Audio device lifecycle (BE-093) beyond whatever `Platform.init` needs to leave SDL audio available; a separate proposal covers it.
- Clipboard, text/IME input, drag-and-drop, display enumeration, multi-window gameplay API, HDR display config.
- Filesystem/clock services (may live under platform later; not part of this boundary).
- Renderer resource API, shader workflow, and NullRenderer design (Agent 3's proposal).

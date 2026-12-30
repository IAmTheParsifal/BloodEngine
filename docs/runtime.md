# Headless runtime (`engine/runtime`)

`engine/runtime` is the minimal pure-logic headless runtime slice (BE-019a). It composes
Core's deterministic `Clock`/`FixedStep`/`Lifecycle` with the renderer API's pure-logic
NullRenderer into an explicit, no-globals runtime that can initialize, run deterministic
fixed steps, present recorded headless frames and shut down cleanly on the VM without a
window, GPU, SDL, audio device or OS calls.

Package dependencies are only `core` and `render_api`; the runtime imports no platform/FFI
module and never constructs a real GPU device.

## API

Constructors (owned config and hooks; no globals, no stored capturing closures):

- `RuntimeConfig { fixed_hz = 60, max_frame_delta_seconds = 0.25, max_catch_up = 8,
  surface_width = 64, surface_height = 64, clear_color = None }` (`@derive(Copy, Show)`),
  with `RuntimeConfig.with_defaults()`.
- `Runtime.new(config, move hooks: H) -> Runtime<H> fails { core.Error }` — validates the
  fixed-step configuration through Core `FixedStep.new` (`INVALID_ARGUMENT` with field
  context). Surface dimensions are validated by `initialize` when the NullRenderer surface
  is created.
- `Runtime.headless() -> Runtime<NoopHooks> fails { core.Error }` — default config + no-op
  hooks.

Hooks (`RuntimeHooks` trait, static dispatch):

```blood
pub trait RuntimeHooks {
    fn init_step(mut s: Self, index: u64) -> () fails { core.Error }
    fn fixed_update(mut s: Self, context: StepContext) -> () fails { core.Error }
    fn shutdown_step(mut s: Self, index: u64) -> () fails { core.Error }
}
```

`StepContext { dt_seconds: f64, step_index: u64 }` carries the fixed dt and the zero-based
sequential update index since the last initialize. `NoopHooks` implements the trait as
no-ops. The runtime owns the hook value; tests/gameplay inspect it read-only through
`Runtime.hooks(r) -> view H` (mutate test state before passing it in, or via hook methods).

Lifecycle methods (each `fails { core.Error }`):

- `initialize()` — `Created`/`Stopped` → `Initialized`. Invalid phases fail
  `INVALID_STATE` without calling steps.
- `run()` — `Initialized` → `Running`; any other phase fails `INVALID_STATE`.
- `shutdown()` — releases completed steps in reverse order and moves to `Stopped`;
  idempotent from `Stopped` (no-op, no host steps). `Created`/`Failed` clear to `Stopped`
  without re-running steps. Best-effort: a failing shutdown step does not stop remaining
  steps, the renderer is still released, the phase becomes `Stopped`, and the first
  shutdown error is returned.
- `step_fixed()` — executes exactly one fixed update with the configured fixed dt. Does
  not advance the clock/FixedStep accumulator and presents no frame. Requires `Running`
  (`INVALID_STATE` otherwise).
- `advance(frame_delta_seconds: f64)` — advances one deterministic frame:
  1. Requires `Running` (`INVALID_STATE` otherwise).
  2. Advances the runtime `Clock` by the sanitized/clamped frame delta matching Core
     FixedStep policy (non-finite/negative → 0; above clamp → clamp; rounded once to whole
     nanoseconds).
  3. Calls `FixedStep.advance(frame_delta_seconds)` and executes `result.steps` fixed
     updates with `result.fixed_dt_seconds` and sequential `StepContext.step_index`.
  4. Presents/records one frame through the NullRenderer: `begin_frame` → one full-viewport
     pass (configured `clear_color`, no draws yet) → `end_pass` → `submit` → `present`.
     A minimized/zero-size surface makes `begin_frame` return `None`, which is a non-fatal
     skipped frame (counted by renderer `frames_skipped`, no presentation).
  5. A failing clock step, update hook or presentation triggers a best-effort reverse-order
     shutdown unwind and returns the **first** error unchanged (a shutdown error during
     unwind never replaces it).

### Ownership and rendering

While initialized/running the runtime owns one `Clock`, one `FixedStep` scheduler and one
NullRenderer `Device` with a single headless `Surface`. Shutdown consumes/destroys the
device, releasing its recorded frames and tables; `initialize` on a subsequent cycle
creates a fresh device/surface and resets run counters. Counters remain readable after
shutdown until the next initialize. Two runtimes created in one process hold entirely
separate state.

The only renderer path is `render_api.NullRenderer` (`backend = "null"`,
`adapter_name = "null"`); the runtime never calls platform, window, GPU or audio APIs.

### Accessors

- State/time: `phase()`, `is_running()`, `config()`, `hooks()`, `elapsed()`,
  `elapsed_seconds()`, `fixed_hz()`, `fixed_dt_seconds()`, `accumulator()`.
- Counters: `frames()` (FixedStep advances, matches Core `FixedStep.total_frames`),
  `fixed_steps()` (completed fixed updates, manual + advance-driven),
  `presented_frames()`, `dropped_fixed_steps()`, `dropped_time()`, `clamped_frames()`,
  `invalid_deltas()`.
- Renderer: `render_stats() -> Option<RenderStats>`, `renderer_info() -> Option<DeviceInfo>`
  (both `None` when no device is active), `recorded_frame_count()`,
  `recorded_frame_width(frame)`, `recorded_frame_height(frame)`,
  `recorded_frame_pass_count(frame)`, `recorded_frame_draw_count(frame)`,
  `recorded_frame_pass(frame, pass)`, `recorded_frame_draw(frame, draw)`.

## Init/shutdown order

The runtime implements `core.LifecycleSteps` with `INIT_STEP_COUNT = 3` steps, indexed in
acquisition order:

| Step | Runtime subsystem | Hook callback |
|---:|---|---|
| 0 | Core services: fresh `Clock`, validated `FixedStep`, reset run counters | `init_step(0)` / `shutdown_step(0)` |
| 1 | Headless renderer: NullRenderer `Device` + single `Surface` sized from config | `init_step(1)` / `shutdown_step(1)` |
| 2 | World/ready slot (game state hooks; ECS world follows in later tasks) | `init_step(2)` / `shutdown_step(2)` |

Initialization runs steps 0 → 1 → 2 and stops at the first failure, unwinding completed
earlier steps via Core `Lifecycle.initialize` (`shutdown_step` in descending order). The
failing step cleans up its own runtime resource before returning (e.g. a hook failure in
step 1 releases the partial renderer); the failing hook index is not treated as completed
and its `shutdown_step` is not called. The first error is preserved and the phase becomes
`Failed`; call `shutdown` to move to `Stopped` before a restart.

Shutdown runs completed steps in descending index order (2 → 1 → 0). Hook
`shutdown_step(i)` is called before the runtime releases step `i`'s resource.

## Fixed-step and frame semantics

- Core defaults apply: 60 Hz fixed rate (`fixed_dt = 1/60 s`), frame delta clamp 0.25 s,
  at most 8 catch-up steps per frame. Non-finite/negative deltas are treated as 0; excess
  full steps beyond the catch-up bound are dropped and reported by
  `dropped_fixed_steps()` / `dropped_time()`; clamp/invalid frames are counted separately.
- `frames()` increments once per `advance` call after `FixedStep.advance`. On an
  update-failure unwind the attempted frame is already counted while `presented_frames()`
  and recorded frames do not include the failed frame.
- `step_fixed()` calls the hook once with the fixed dt and does not touch the clock,
  scheduler accumulator or renderer. It increments `fixed_steps()` only after the hook
  succeeds.
- Fixed-step order in this slice is: hook `fixed_update` (gameplay/test slot) per step,
  then frame presentation after all due steps of the frame. The full approved phase
  schedule (`Fixed.PrePhysics`, physics sync/step, `Fixed.PostPhysics`, `Frame.Update`,
  `Frame.RenderPrepare`, system registry) is BE-029 and not implemented here.

## Implemented

- Explicit-dependency headless `Runtime` with owned `Clock`, `FixedStep`, NullRenderer
  `Device`/`Surface`, and `RuntimeHooks` static-dispatch callbacks.
- Core `Lifecycle` integration: `initialize`, `run`, `shutdown`, restart from `Stopped`,
  reverse-order init unwind, best-effort reverse shutdown, preserved first errors,
  `INVALID_STATE` transitions, idempotent shutdown.
- Deterministic `step_fixed` and `advance` (zero/small/exact/multiple/fractional/clamped/
  huge/invalid deltas matching Core FixedStep policy).
- Per-frame NullRenderer presentation with one recorded full-viewport pass and configurable
  clear color; stats and recorded-frame accessors; skipped-frame handling.
- Update-failure and presentation-failure unwind through shutdown while preserving the
  original error.
- VM tests in `engine/runtime/runtime_tests.blood`.

## Deferred

- Full system schedule/phases, system registry, ordering/IDs and runtime phase slots
  (BE-029); input/action maps (BE-083+); audio; physics world/adapters; ECS world/scene
  loading; editor; CLI `bloodengine test` (BE-103); examples.
- Windowed runtime, platform event ingestion, real GPU renderer/`render_sdlgpu`, window
  resize notification API (surface starts at configured size; `begin_frame` skip path is
  handled but no runtime resize method is exposed yet).
- Variable-rate frame update/render-preparation hooks, draw submission (currently a
  clear-only pass), and host monotonic-clock sampling (deltas are injected explicitly).
- Native compilation/execution and GPU/window/audio verification remain blocked by the
  missing toolchain/SDL3; all checks are VM-only.

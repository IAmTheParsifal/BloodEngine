# Core runtime primitives: time, fixed-step scheduling and lifecycle

`engine/core` provides three deterministic, dependency-free primitives for the headless
runtime (`BE-011`, `BE-012`, `BE-013`): `Duration`/`Clock`, `FixedStep`, and `Lifecycle`.
None of them read a wall clock, touch the OS/GPU, or keep global state; callers inject
time samples and supply their own steps. All errors are `core.Error` values with a stable
`ErrorCode` (see `engine/core/lib.blood`).

## Time units (`time.blood`)

- Canonical unit: **integer nanoseconds** (`NANOS_PER_SECOND = 1_000_000_000`, `i64`).
- `Duration` is a signed span stored as exact whole nanoseconds. Avoids binary-float
  drift when accumulated.
  - `Duration.zero()`, `Duration.from_nanos(nanos)`, `Duration.nanos()`.
  - `Duration.from_seconds_f64(seconds)` rounds to the nearest nanosecond and fails with
    `INVALID_ARGUMENT` for NaN, infinite, or `|seconds| > MAX_DURATION_SECONDS`
    (`9_000_000_000.0`, about 285 years).
  - `Duration.as_seconds_f64()`, `Duration.is_zero()`, `Duration.is_negative()`.
- `Clock` is a deterministic, manually advanced monotonic clock (`Clock.new()`,
  `Clock.elapsed()`). `Clock.advance(mut clock, delta: Duration) -> Duration` adds a
  non-negative delta and returns the new elapsed time; a negative delta or 64-bit
  nanosecond overflow fails with `INVALID_ARGUMENT` and leaves the clock unchanged.
- **Runtime injection:** tests use `Clock` (or raw `f64` frame deltas) directly. A future
  host time source samples a platform monotonic timer, converts the sample to a
  `Duration`, and advances/feeds the runtime; Core never calls the host clock or sleeps.

## Fixed-step scheduler (`fixed_step.blood`)

Approved defaults (`docs/contracts/m0_spike_contract.md` section 7):

| Constant | Value | Meaning |
|---|---|---|
| `DEFAULT_FIXED_HZ` | `60` | Fixed simulation rate in hertz |
| `DEFAULT_MAX_FRAME_DELTA_SECONDS` | `0.25` | Frame-delta clamp in seconds |
| `DEFAULT_MAX_CATCH_UP` | `8` | Maximum fixed steps reported per frame |
| `MAX_FIXED_HZ` | `100_000` | Validation bound for `hz` |
| `MAX_FRAME_DELTA_LIMIT_SECONDS` | `60.0` | Validation bound for the clamp |

Construction:

- `FixedStep.with_defaults()` — 60 Hz, 0.25 s clamp, 8 catch-up steps.
- `FixedStep.new(hz, max_frame_delta_seconds, max_catch_up)` — validated; fails with
  `INVALID_ARGUMENT` and `context.field` set to `hz`, `max_frame_delta_seconds`, or
  `max_catch_up` when `hz` is 0 or above `MAX_FIXED_HZ`, the clamp is non-finite, not
  positive or above `MAX_FRAME_DELTA_LIMIT_SECONDS`, or `max_catch_up` is 0.

`FixedStep.advance(mut scheduler, frame_delta_seconds: f64) -> StepResult` applies the
following per-frame policy, in order:

1. A non-finite (NaN/Inf) or negative delta is treated as `0` (`invalid_delta = true`,
   counted in `invalid_deltas`); `-0.0` counts as zero.
2. A delta above `max_frame_delta_seconds` is clamped to the cap (`clamped = true`,
   counted in `clamped_frames`). Clamped excess time is discarded, not added to
   `dropped_time`.
3. The (sanitized, clamped) delta is rounded once to the nearest nanosecond.
4. Time is accumulated in exact integer units of `1 / (hz * NANOS_PER_SECOND)` seconds
   (one wall nanosecond adds `hz` units; one fixed step is `NANOS_PER_SECOND` units).
5. The number of fixed steps due is `floor(accumulator / step)`. At most `max_catch_up`
   steps are reported; full steps due beyond the bound are dropped, never queued, and
   recorded in `dropped_steps` / `dropped_time` (floor whole nanoseconds).
6. The fractional remainder below one fixed step is preserved for the next frame.

`StepResult` (`@derive(Copy)`) fields: `steps`, `fixed_dt_seconds` (`1.0 / hz`),
`accumulator` (fractional remainder truncated to whole nanoseconds), `dropped_steps`,
`dropped_time`, `clamped`, `invalid_delta`, `catch_up_limited`.

`FixedStep` exposes the configuration (`hz()`, `fixed_dt_seconds()`,
`max_frame_delta_seconds()`, `max_catch_up()`), the current fractional remainder
(`accumulator()`), and cumulative diagnostics across frames: `total_frames()`,
`total_steps()`, `dropped_steps()`, `dropped_time()`, `clamped_frames()`,
`invalid_deltas()`. A caller executes `result.steps` fixed updates of
`result.fixed_dt_seconds` each; the scheduler itself never loops and needs no clock.

## Application lifecycle (`lifecycle.blood`)

Phases (`LifecyclePhase`, with `as_str()` returning the uppercase names used in errors):

```text
Created --initialize(ok)--> Initialized --run--> Running
   |                            |                   |
   | initialize(fail)           | shutdown          | shutdown
   v                            v                   v
 Failed --shutdown--> Stopped <--+-------------------+
                       ^  |
                       +--+--initialize (restart cycle)
```

Explicit operations on `Lifecycle` (`Lifecycle.new()` starts in `Created`):

- `Lifecycle.initialize(mut lifecycle, mut host)` — allowed from `Created` or `Stopped`
  (explicit restart cycle). Calls `host.init_step(i)` for `i = 0..init_step_count()` in
  ascending order. Success sets `Initialized` and `completed_steps = step count`.
  Failure of step `i` unwinds steps `i-1 ..= 0` via `host.shutdown_step(j)` in descending
  order; cleanup errors during that unwind are ignored, the phase becomes `Failed`,
  `completed_steps` resets to `0`, and the original init error is returned unchanged
  (the first error is preserved).
- `Lifecycle.run(mut lifecycle)` — transitions `Initialized -> Running`; any other phase
  fails with `INVALID_STATE` and leaves the lifecycle unchanged.
- `Lifecycle.shutdown(mut lifecycle, mut host)` — from `Initialized` or `Running`, calls
  `host.shutdown_step(j)` for `j = completed_steps-1 ..= 0`, resets `completed_steps` to
  `0` and enters `Stopped`. Shutdown is best-effort: a failing shutdown step does not stop
  the remaining steps; the first shutdown error is returned after teardown and the phase
  is still `Stopped`. From `Created` no steps run. From `Failed` no steps re-run (they
  were already unwound by `initialize`) and the phase becomes `Stopped`. From `Stopped`
  shutdown is an idempotent no-op that succeeds without calling the host.
- Invalid transitions fail with `INVALID_STATE`, include the operation, current phase and
  expected phase in the message, carry a `suggestion`, and do not call the host.
- Accessors: `phase()`, `completed_steps()`, `is_running()`.

`LifecycleSteps` is the host trait supplying steps:

```blood
pub trait LifecycleSteps {
    fn init_step_count(s: Self) -> u64
    fn init_step(mut s: Self, index: u64) -> () fails { Error }
    fn shutdown_step(mut s: Self, index: u64) -> () fails { Error }
}
```

Implement it on the runtime/composition type that owns the subsystems; steps are indexed
in acquisition order and shutdown uses the same indices in reverse order. Static trait
dispatch means no stored capturing closures or dynamic dispatch are needed in Blood
0.0.27.

## Out of scope

- Runtime composition, frame orchestration, event ingestion, input edge semantics and
  system registration (Agent 4 / `BE-019a`, `BE-029`).
- Host monotonic clock, sleep, SDL/platform calls, logging (BE-015) and engine
  configuration (BE-016).

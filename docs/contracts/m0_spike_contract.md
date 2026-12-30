# M0 Technology-Spike Contract (Stage A)

- **Status:** Approved by Agent 0, 2026-12-30. Amendments require Agent 0 approval.
- **Scope:** M0 feasibility (`IMPLEMENTATION_PLAN.md` §8 Epic 00, gate BE-010). No full renderer, ECS, editor or broad subsystem implementation before the gate passes.
- **Source of truth:** `IMPLEMENTATION_PLAN.md` (scope, backlog, gates) and `AGENT_ROLES_AND_PROMPTS.md` (rules, task template, completion report).

## 1. Build and toolchain contract

- Blood is pinned to `0.0.27`; the workspace (`workspace.blood`) sets `toolchain: "0.0.27"` and is owned by Agent 1.
- Logical module layout and dependency direction are fixed by `IMPLEMENTATION_PLAN.md` §3.1/§3.2. Physical Blood package/workspace layout must follow the pinned toolchain and is decided by Agent 1 in BE-001, preserving the ownership map in `AGENTS.md`.
- No dependency, compiler version or native archive is added without Agent 0 approval and a recorded exact version/hash (BE-002).
- Verified commands today: `blood check`, `blood lint`, `blood test --engine vm`. Blocked today: `blood test` (native), `blood build`, `blood run` (no Clang/MSVC/Windows SDK). `docs/setup.md` (Agent 1, BE-001) is the authoritative setup/verification document; it must distinguish **verified** from **untested** steps.
- Definition of "verified" for any agent report: the exact command was run by that agent and its observed outcome is quoted. "Compiles" is never evidence of runtime behavior.
- **Storage rule:** nothing is stored on `C:`. Point `TEMP`/`TMP`, `BLOOD_CACHE_DIR`, `BLOOD_PKG_CACHE` and `BLOOD_DB` at `E:` for every command; experiments live under `E:\Temp` and are deleted when done. Verified values are listed in `AGENTS.md`.
- **Remote:** `origin` is `https://github.com/IAmTheParsifal/BloodEngine` (`main`). Agent 0 commits and pushes after each integrated batch; specialists leave git mutations to Agent 0.

## 2. Platform ↔ graphics boundary (M0 proposal required, signature-level approval before coding)

Agent 1 proposes (`docs/proposals/platform_graphics_boundary.md`), Agent 3 reviews, Agent 0 approves before BE-006 implementation.

| Concern | Owner | Contract |
|---|---|---|
| SDL init/shutdown, window creation & lifetime, event polling/translation, resize events | Agent 1 (`engine/platform/`) | Engine-owned window/handle + normalized event types. SDL types never leave `engine/platform/`. |
| Native window handle access needed by SDL_GPU swapchain | Agent 1 exposes an internal boundary accessor; Agent 3 consumes it | Allowed only across the platform↔renderer boundary, not in gameplay APIs. |
| SDL_GPU device creation/destruction, swapchain association, buffers, textures, shaders/pipelines, frame acquire/encode/submit/present, resize handling | Agent 3 (`engine/renderer/sdl_gpu/`) | Engine-owned typed handles from `engine/renderer/api/`; no SDL_GPU types in public signatures. |
| Event loop driving | Agent 1 pumps events; Agent 3 presents frames | A single loop owned by platform/runtime; renderer never blocks on OS events and never creates a second window. |
| Shutdown order | Fixed below | Platform stops event pumping → renderer waits for GPU idle, destroys swapchain and GPU resources → GPU device destroyed → window destroyed → SDL quit. Initialization failure unwinds in reverse order of successful steps and reports an actionable error. |
| Headless mode | Agent 3 provides NullRenderer (BE-018); Agent 4 consumes it | No window, GPU device, display or audio device required for headless tests. |

## 3. Cross-module conventions (approved in ADR 0003 / ADR 0004)

- **Handles:** typed handle = index + generation (or Blood-0.0.27-verified equivalent); stale/double-destroy invalid handles are rejected and tested. Ownership and destruction are explicit.
- **Errors:** stable `code` in UPPER_SNAKE, human `message`, optional structured context (`file`, `field`, `entity`, `component`, `asset`). CLI JSON envelope: `{ "success": bool, "command": str, "errors": [...], "warnings": [...], <result fields> }`. JSON must be valid on success and failure; stdout is for results, stderr for human diagnostics.
- **Coordinates/units:** right-handed, +Y up, camera looks along -Z, 1 unit = 1 m in 3D; 2D in XY (+X right, +Y up); screen/UI top-left origin (+Y down); radians internally; column vectors, column-major matrices, `v' = M * v`, `world = parent_world * local`; quaternions `(x,y,z,w)`; engine clip depth [0,1]; backend flips stay in backend. Full text: ADR 0004.
- **Data formats:** versioned JSON (`version` integer) + schema in `schemas/`; unknown fields ignored with warning by default, strict mode rejects; missing/invalid/duplicate/malformed fields produce structured file+field errors; failed load leaves live state untouched; asset references use stable logical IDs; no runtime/backend-specific data serialized.
- **Naming:** Blood types PascalCase, functions/fields snake_case, constants UPPER_SNAKE, files snake_case (follow `blood guide naming` / `blood guide style`); module directories match `IMPLEMENTATION_PLAN.md` §3.2.
- **Tests:** deterministic, headless by default, injected services via `provide`; unit tests live with/next to their module owner; integration tests/examples/fixtures belong to Agent 4; every task adds or updates tests for behavior it changes.

## 4. M0 assignments (Stage A)

| Assignment | Agent | Objective | Deliverable (this round) | Status |
|---|---|---|---|---|
| M0-BOOTSTRAP | Agent 0 | Repo bootstrap: AGENTS.md, ADR 0001–0004, M0 contract, task board, git init | `AGENTS.md`, `ADR/*`, this contract, `IMPLEMENTATION_PLAN.md` §17, initial commit | Done |
| M0-PLATFORM (pre-work for BE-001..BE-005, BE-009) | Agent 1 | Verify exact toolchain/native dependency state; document setup + pinning proposal; propose platform↔graphics boundary | `docs/setup.md`, `docs/proposals/platform_graphics_boundary.md` | Assigned |
| M0-CORE (pre-work for BE-014, BE-017, BE-020..BE-028, BE-030..BE-037) | Agent 2 | Probe Blood 0.0.27 syntax with a minimal compile/test experiment; propose verified core/math/ECS/scene/asset contract | `docs/proposals/core_foundation_contract.md` | Assigned |
| M0-GRAPHICS (pre-work for BE-006..BE-008, BE-050) | Agent 3 | Inspect SDL3/SDL_GPU/shader tooling availability; propose renderer API, resource lifetime, NullRenderer and feasibility evidence plan; review platform boundary when available | `docs/proposals/renderer_contract.md` | Assigned |
| M0-QA (pre-work for BE-019, BE-103, BE-135) | Agent 4 | Verify headless VM test workflow; write test strategy, runtime update-order proposal and first harness task definition | `docs/proposals/test_strategy.md` | Assigned |

**Stage A exit:** Agent 0 reviews all proposals, resolves conflicts, signs off platform↔graphics boundary and coordinate/core contracts, updates ADRs, and only then releases bounded M0 implementation tasks (BE-001..BE-010). No specialist starts BE-006..BE-008 until the boundary contract is approved.

## 5. Escalation

Any missing prerequisite, unverifiable API assumption or conflict with these contracts goes to Agent 0 as a blocker report (attempted, exact error, category, minimal repro, alternatives, decision required). Do not invent a workaround API.

## 6. M0 proposal decisions (Agent 0, 2026-12-30)

Reviewed proposals: `docs/proposals/platform_graphics_boundary.md` (Agent 1, commit `6408afe`) and `docs/proposals/renderer_contract.md` (Agent 3, commit `6dc2842`). The platform↔graphics boundary and the renderer contract are **approved as the M0 contract** with these decisions:

1. **Boundary + naming:** renderer-owned `Device` / `Surface` (attach seam in `render_sdlgpu` facade; `render_api` stays platform-free and native-free). `NativeWindowHandle` is internal to platform ↔ `render_sdlgpu` only. Device is created without a window, then `Surface` attaches to it. One surface per device for M0/Alpha (second attach → `INVALID_STATE`). `notify_resized(0, …)` means minimized; `begin_frame` returns `None` and the frame is skipped non-fatally. Shutdown order unchanged: resources → `Surface.detach` → `Device.destroy` → window destroy → `Platform.shutdown`; init failure unwinds in reverse. Renderer calls are main-thread only. Headless paths never init SDL or create a GPU device. Platform keeps pump-events ownership; the runtime/BE-005 smoke loop calls `notify_resized` before acquiring each frame.
2. **Error codes:** approve the joint additive list for `core.ErrorCode` (Agent 2 adds with `as_str` + tests): `PLATFORM_INIT_FAILED`, `PLATFORM_ALREADY_INITIALIZED`, `WINDOW_CREATE_FAILED`, `INVALID_STATE`, `DEVICE_LOST`, `OUT_OF_MEMORY`, `SHADER_LOAD_FAILED`, `GPU_DEVICE_CREATE_FAILED`, `SURFACE_ATTACH_FAILED`, `RESOURCE_CREATION_FAILED`. Existing codes are reused where they fit (`INVALID_ARGUMENT`, `INVALID_HANDLE`). `MALFORMED_JSON` was already added by Agent 2 for scene parsing.
3. **Present mode:** engine-owned `PresentMode { Vsync, Immediate }`, default `Vsync`; an unsupported requested mode fails `INVALID_ARGUMENT` with no silent fallback (verify actual support against the pinned SDL3 in BE-006).
4. **Shader language/tool:** deferred until BE-006 reports the actual SDL_GPU backend/shader formats available. The renderer contract stays binary-blob agnostic; the exact tool and version are pinned in BE-007/BE-002. No shader-tool assumption is baked into public APIs.
5. **Formats (swapchain/sRGB/depth/textures):** backend selects a supported 8-bit swapchain format and its depth format, records them in `DeviceInfo`/documentation, and treats texture formats explicitly with no implicit gamma conversion in the API. Straight alpha with `SrcAlpha` / `OneMinusSrcAlpha` blending is the default and must be verified in BE-007. Concrete `TextureFormat` lists wait on SDL3 headers (BE-006).
6. **2D pixel-space camera:** default `Camera2D` stays +Y-up world with bottom-left world origin; screen-space top-left mapping happens only at the 2D camera API boundary and is verified by an asymmetric sprite test in BE-007.
7. **Device loss:** stop loop + ordered teardown; no automatic recovery in M0/Alpha.
8. **M0/Alpha resource scope:** only `push_uniform_data`, textures/samplers and vertex/index buffers with a single active frame. No uniform-buffer resources, offscreen targets, multi-frame-in-flight or render graph until a concrete consumer exists.
9. **NullRenderer:** recorded-frame accessor concept approved; exact accessor API finalized in BE-018 with Agent 4 review.
10. **Package layout intent:** `render_api` / `render_common` / `render_2d` / `render_3d` / `render_sdlgpu`; exact manifests in BE-050/BE-001; `render_api` must not depend on platform/native code.
11. **`WindowHandle` unification** with `core.Handle<T>` is optional and deferred to BE-005; no renderer-facing impact.
12. **Platform move-only:** keep affine types with `move` parameters (no `linear struct`) until BE-003 verifies Blood 0.0.27 linear semantics.
13. **Prerequisite installs:** SDL3, shader tools and the native toolchain need human approval, E:-only storage, and entry in `docs/setup.md`; no local machine paths in repo docs.

Open verification gate: BE-006..BE-008 remain NOT RUN until the prerequisites exist. All SDL_GPU symbols, enums, formats and behaviors in the proposals remain unverified assumptions until then.

## 7. M0-QA proposal decisions (Agent 0, 2026-12-30)

Reviewed proposal: `docs/proposals/test_strategy.md` (Agent 4). Approved as follows:

1. **Per-frame and fixed-step order (§4.3): approved.** Outer frame: event ingestion → input apply (pending pressed/released edges survive frames with zero fixed steps; consumed by the first fixed step of the frame; later catch-up steps see held state only) → fixed simulation loop (bounded) → optional variable-rate visual/UI update (no deterministic gameplay mutation) → render preparation → presentation (`notify_resized` before acquire; `None` frame is a non-fatal skip). Fixed step order: `Fixed.PrePhysics` → transform propagation (pre-physics) → `PhysicsSyncIn` → `PhysicsStep` → `PhysicsSyncOut` → `Fixed.PostPhysics` → transform propagation (post-fixed).
2. **Fixed-step defaults (§4.4): approved for BE-012.** 60 Hz default; non-finite/negative frame deltas treated as 0; frame delta clamped to 0.25 s; at most 8 catch-up fixed steps per frame; excess time dropped and recorded in a runtime diagnostic counter (e.g. `dropped_fixed_steps`/dropped time). Accumulator/fixed-step primitives live in Core (BE-012); Runtime consumes them (no duplicate accumulator logic).
3. **System registry phases (§4.5): approved for BE-029.** Gameplay-registerable phases in execution order: `Fixed.PrePhysics` → `Fixed.PostPhysics` → `Frame.Update` → `Frame.RenderPrepare`. Execution order within a phase: explicit order ascending, then registration sequence. Systems have a stable unique ID; duplicate IDs are rejected with a structured error; explicit unregister; registering after init is rejected unless an approved API says otherwise. Physics/input/transform/presentation slots stay runtime-owned.
4. **Test placement:** package-local `*_tests.blood` first; cross-package integration tests and examples live in top-level `tests/` and `examples/` workspace members added by Agent 1/orchestrator when the first real consumer exists (not yet). No package adds itself to `workspace.blood` without orchestrator assignment.
5. **BE-103 test exit codes:** adopt 0 = all selected tests passed (explicit documented skips listed with reasons), 1 = at least one selected test failed/runtime error, 2 = usage/selection/lane-unavailable/infrastructure error; `success=false` with structured `errors[]`; JSON summary fields in §3.4 are the baseline and must be reconciled with Agent 1's `docs/cli_contract.md` in BE-103.
6. **Headless test harness slice `BE-019a`:** accepted as the definition of the first runtime task once Core lifecycle/fixed-step primitives (`BE-011`, `BE-012`) and the renderer API/NullRenderer slice (`BE-018`) are available; owner Agent 4; `engine/runtime` member added by orchestrator then.

## 8. M1-track integration decisions (Agent 0, 2026-12-30)

Integration batch `304a076` verified by Agent 0: `blood check` PASS, `blood lint` 0 findings, `blood test --engine vm` 71/71 passed. Delivered: scene v1 (Agent 2), CLI skeleton (Agent 1), physics2d/physics3d query slice (Agent 4), `render_api` + NullRenderer + resource-handle lifetime slice (Agent 3).

1. **Scene v1 accepted.** `engine/scene`, `schemas/scene.schema.json`, `docs/scene_format.md`. Sprite is parsed/serialized in the model; ECS sprite storage is deferred until runtime sprite storage exists.
2. **CLI skeleton accepted.** `tools/cli`, `docs/cli_contract.md`. Implemented commands: `version`, `help`; global `--format text|json`; exit codes 0 (success), 2 (usage/unknown/planned-unimplemented), 1 reserved for command failure. Unknown and planned commands fail closed with `NOT_FOUND`; a dedicated NOT_IMPLEMENTED code is deferred until the first planned command is implemented.
3. **Physics query slice accepted.** `engine/physics/2d`, `engine/physics/3d`, `docs/physics.md`. `Aabb2`/`Aabb3` constructors use `std.f32.min/max` which sanitizes NaN inputs; non-finite box rejection applies to directly constructed structs (documented in `docs/physics.md`). Deferred: collision response, triggers, broadphase, ECS adapters.
4. **`render_api` slice accepted with recorded deviations from proposal §2:** frame/resource operations take `mut d: Device`; `Surface` is `Copy` and `present(s, mut d)` / `detach(s, mut d)` take the device (one surface per device enforced by a device flag); `Device.wait_idle` is infallible for NullRenderer; `Frame` is a move-only token; a failed `submit` with an open pass consumes the token and aborts the frame; recorded-frame accessors are `Device.frame_count`, `frame_width`, `frame_height`, `frame_pass_count`, `frame_draw_count`, `frame_pass(frame, pass)`, `frame_draw(frame, draw)`. `render_sdlgpu` must match this surface or request alignment in BE-055; Agent 4 reviews the accessors in BE-019a. Deferred: `write_buffer`/`write_texture`/`push_uniform_data`, `bind_texture`, `IndexType`, depth targets, shader blob validation beyond non-empty, SDL_GPU backend, 2D/3D modules, batching.
5. **Verification scope:** all checks above are VM-only (`blood check`/`lint`/`test --engine vm`). Native build/FFI/SDL_GPU remain blocked and unverified; M0 gate is not claimed.

## 9. M1-track integration decisions — round 2 (Agent 0, 2026-12-30)

Integration batch `e486afb` verified by Agent 0: `blood check` PASS, `blood lint` 0 findings, `blood test --engine vm` 117/117 passed. Delivered: core time/clock + fixed-step scheduler + lifecycle (Agent 2), 2D broadphase (Agent 4), CLI `validate`/`inspect` (Agent 1), `render_2d`/`render_3d` camera math (Agent 3).

1. **Core runtime primitives accepted.** `Duration` exact integer nanoseconds; deterministic manually-advanced `Clock`; `FixedStep` with defaults 60 Hz / 0.25 s clamp / max 8 catch-up steps, exact integer-scaled accumulator, non-finite/negative delta treated as 0, excess full steps dropped and counted (`dropped_time` counts catch-up-dropped steps; clamp excess is signalled separately via `clamped`/`clamped_frames`), config validated (max 100 kHz, max clamp 60 s). `Lifecycle` phases `Created/Initialized/Running/Stopped/Failed` via the static `LifecycleSteps` trait; invalid transitions return `InvalidState`; init failure unwinds completed steps in reverse preserving the first error; shutdown is best-effort reverse order preserving the first shutdown error and is idempotent; restart from `Stopped` is allowed. BE-019a runtime must own one `Clock` + `FixedStep` per runtime and execute `result.steps` fixed steps per frame.
2. **2D broadphase accepted.** `SpatialGrid2` keyed by caller-supplied `u64` ids; closed-extent cell assignment; objects covering more than 256 cells (or beyond ±1e15 cell coordinate) use the large-object fallback (always paired/returned, never dropped); `candidate_pairs` is a deterministic sorted unique superset of `overlap_aabb2` overlaps; `query_aabb` is a deterministic sorted unique superset. Callers narrow-test with `overlap_aabb2`. Deferred: 3D broadphase, pair caching.
3. **CLI `validate`/`inspect` accepted.** Pure `run_with_input(args, input)` entry; `validate [--strict]` (lenient warnings propagate to `warnings[]`; strict rejects the first unknown field/component), `inspect` emits a deterministic entity/hierarchy/component summary in text and JSON; scene/validation failures exit 1 with structured errors; `context.file` is the virtual label `"<stdin>"`; calling `validate`/`inspect` via `run(args)` without input is a usage error (exit 2). Planned commands remain fail-closed. A `--file NAME` label flag and native Stdio/Fs wiring are deferred.
4. **Camera math accepted.** `render_2d.Camera2D` (center, ortho_height, near, far) and `render_3d.Camera3D` (position, rotation quat, fov_y, near, far + `from_look_at`); right-handed, -Z forward, engine clip depth [0,1], column-major; 2D keeps vertical `ortho_height` fixed on resize (horizontal span follows aspect); screen top-left mapping lives only in `world_to_screen`/`screen_to_world`. Decision: accept the documented `Camera2D` `near`/`far` as signed view-space distances along -Z (defaults -1/1, world z=0 at depth 0.5) for Alpha; the 2D sprite path and backend must honor this, or Agent 3 proposes a clarification before BE-061. Invalid inputs fail `core.Error` `INVALID_ARGUMENT` with field context. Cameras take `u32` viewport dimensions; wiring to `render_api` `Viewport`/frames is deferred to BE-061/BE-071.
5. **Verification scope:** all checks above are VM-only (`blood check`/`lint`/`test --engine vm`). Native build/FFI/SDL_GPU remain blocked and unverified; M0 gate is not claimed.

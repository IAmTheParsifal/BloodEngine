# BloodEngine — Architecture & Implementation Plan

> **Document type:** Engineering execution plan  
> **Project status:** Pre-production / architecture and feasibility stage  
> **Primary language:** Blood  
> **Initial platform:** Native desktop  
> **Initial graphics scope:** 2D and 3D  
> **Editor strategy:** Minimal native editor; runtime and CLI take priority

This document is the working source of truth for AI coding agents implementing BloodEngine. Agents should follow the architecture, ownership boundaries, dependency order, and acceptance criteria below. When an implementation detail conflicts with this document, do not silently redesign the system: raise an architecture proposal for the orchestrator to review and update this document when the decision is accepted.

---

## 1. Product definition

BloodEngine is a small, modular, native-first 2D/3D game engine written primarily in Blood. It is intended to be easy for both human developers and AI coding agents to understand, extend, build, run, inspect, and test.

The engine is **not** intended to compete with Unity or Unreal on feature breadth. Its differentiator is a compact runtime with consistent APIs, machine-readable project data, clear diagnostics, a useful CLI, automated verification, and predictable source-code conventions.

### 1.1 Alpha product goals

The Alpha release should provide:

- A native game runtime.
- A shared rendering/resource architecture with 2D and 3D rendering paths.
- An ECS with entity lifecycle and component queries.
- Transform hierarchy and JSON scene serialization.
- A stable-ID asset manifest and basic asset pipeline.
- Keyboard, mouse, and gamepad input abstractions.
- Basic audio playback.
- Basic 2D collision detection and 3D collision queries.
- A minimal native scene editor.
- A CLI with JSON diagnostics and project/scene inspection.
- Headless execution and automated tests.
- One complete 2D example game and one complete 3D example game.
- Documentation and agent instructions sufficient for an agent to implement a small game without manually editing engine internals.

### 1.2 Non-goals for the initial Alpha

Do not implement these unless the orchestrator explicitly moves them into scope:

- Multiplayer or networking.
- A custom scripting language or scripting VM.
- Visual scripting.
- Advanced animation graphs or cinematic timelines.
- Advanced PBR rendering, a node-based material editor, or a large shader graph system.
- Full-featured terrain or world-building tools.
- Complex rigidbody simulation in 3D.
- Multiple production graphics backends.
- Browser/WebAssembly support as an Alpha requirement.
- A complete IDE or Unity-style editor.

### 1.3 Product priorities

In priority order:

1. Correctness and reliability.
2. A small, consistent public API.
3. Agent-operable tooling and machine-readable diagnostics.
4. Working 2D and 3D rendering.
5. Fast iteration and understandable code.
6. Performance appropriate for small and medium-sized indie games.
7. Editor convenience.

Do not sacrifice correctness or API clarity for premature optimization.

---

## 2. Architecture decisions

The following decisions are the default architecture. Any change requires an Architecture Decision Record (ADR) approved by the orchestrator.

| Area | Decision | Notes |
|---|---|---|
| Main language | Blood | Pin an exact compiler/toolchain version. |
| Platform strategy | Native desktop first | Windows, Linux, and macOS are goals; validate each target rather than assuming parity. |
| Native platform layer | SDL3 | Windowing, events, input integration, and platform services. |
| Initial GPU interface | SDL_GPU | Validate the required features and shader workflow during the feasibility spike. |
| Rendering architecture | Shared renderer API | 2D and 3D paths share device/resource/frame infrastructure. |
| ECS | Sparse-set ECS | Keep component data simple and storage predictable. |
| Scene format | Versioned JSON | Define schemas and migration policy. |
| Prefab format | Versioned JSON | Reuse scene/component serialization conventions. |
| Asset identity | Stable logical asset IDs | Do not expose source paths as persistent runtime identity. |
| 2D physics | Small in-house implementation initially | AABB, circle, triggers, raycasts, simple response. |
| 3D physics | Queries first | Bounding-volume queries and raycasts; full solver deferred. |
| Audio | SDL3 audio facilities or a validated small backend | Keep the public audio API backend-independent. |
| Editor | Minimal native application | Thin client over runtime and scene APIs. |
| Agent interface | CLI + JSON output + docs | No agent should need to parse human-only terminal output. |
| Tests | Unit, property, integration, rendering regression | Headless tests must not require a GPU. |
| Secondary targets | Deferred | Revisit WebAssembly after native Alpha architecture stabilizes. |

### 2.1 Blood toolchain risk policy

Blood is an evolving language/toolchain. Treat compiler and standard-library changes as compatibility risks.

- Pin the exact Blood compiler version used by the repository.
- Commit dependency and build lockfiles where supported.
- Do not upgrade the compiler automatically in normal feature branches.
- Isolate FFI declarations and native ABI code in the platform integration layer.
- Keep a small native interop shim when direct FFI is brittle or unsafe.
- Add compile and runtime smoke tests for all external bindings.
- Verify Blood syntax and APIs against the pinned compiler; do not invent syntax based on examples from other languages.
- Any compiler upgrade must be a dedicated change with a full test run and a documented compatibility report.

### 2.2 SDL_GPU feasibility policy

SDL_GPU is the proposed initial GPU interface, not an assumption that all target platforms or features already work in the intended configuration.

The feasibility spike must prove:

- Device creation and destruction.
- Swapchain/frame acquisition and presentation.
- Vertex and index buffers.
- Texture upload and sampling.
- Shader compilation/loading for the selected target platforms.
- A depth-tested 3D draw.
- A 2D textured draw.
- Resource cleanup on normal shutdown and error paths.

If a critical platform or shader constraint blocks this path, the platform and graphics agents must present alternatives to the orchestrator before broad renderer implementation begins.

### 2.3 Coordinate and unit conventions

The core math and rendering contracts must define these before gameplay APIs are implemented:

- World coordinate handedness.
- Up axis.
- Forward axis.
- Distance unit convention.
- Angle unit convention (radians internally recommended).
- Matrix storage and multiplication convention.
- Camera projection conventions.
- 2D screen-space origin and axis direction.
- Conversion between engine clip space and backend clip space.

The engine's public coordinate convention must not leak backend-specific clip-space rules into gameplay code.

---

## 3. Architecture overview

```text
Game Project
  |-- Blood gameplay source
  |-- project configuration
  |-- scenes and prefabs (versioned JSON)
  |-- asset manifest and source assets
  `-- materials and other data files
          |
          v
BloodEngine Runtime API
  |-- Core / Math
  |-- ECS / Transform hierarchy
  |-- Scene / Prefab
  |-- Asset management
  |-- Input / Audio / Physics
  |-- Debugging and profiling interfaces
  `-- Renderer API
          |-- 2D renderer
          |-- 3D renderer
          `-- Shared resource and frame management
                    |
                    v
               SDL_GPU backend
                    |
                    v
              SDL3 platform layer
                    |
                    v
             Native operating system

Developer tools:
  CLI / Validator / Importer / Profiler / Minimal Editor
  These tools consume public runtime APIs and project formats.
```

### 3.1 Dependency rules

The dependency direction is one-way. Lower-level modules must never depend on higher-level modules.

- `core` has no engine-module dependencies.
- `math` may depend on `core` only where necessary; ideally it remains mostly standalone.
- `platform` depends on `core` and native libraries, not ECS or gameplay modules.
- `render_api` depends on `core` and `math`, not on ECS internals.
- `render_sdlgpu` implements `render_api` and depends on `platform` plus SDL_GPU bindings.
- `ecs` depends on `core`; it should not depend on rendering, audio, or physics implementations.
- `scene` depends on `ecs`, `math`, and serialization support.
- `assets` depends on `core` and platform file services; backend upload is mediated through resource interfaces.
- `input` and `audio` depend on platform abstractions, not on gameplay code.
- `physics2d` and `physics3d` depend on `math` and `core`; ECS integration is performed by runtime adapters.
- `runtime` composes the subsystems.
- `editor` and CLI tools consume public runtime/project APIs. They must not reach into private subsystem storage.

### 3.2 Suggested repository layout

```text
blood-engine/
├── AGENTS.md
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── ADR/
│   ├── 0001-native-platform-and-sdl.md
│   ├── 0002-renderer-architecture.md
│   ├── 0003-ecs-storage.md
│   └── 0004-project-and-scene-format.md
├── engine/
│   ├── core/
│   ├── math/
│   ├── platform/
│   │   └── sdl3/
│   ├── ecs/
│   ├── scene/
│   ├── assets/
│   ├── renderer/
│   │   ├── api/
│   │   ├── common/
│   │   ├── 2d/
│   │   ├── 3d/
│   │   └── sdl_gpu/
│   ├── input/
│   ├── audio/
│   ├── physics/
│   │   ├── 2d/
│   │   └── 3d/
│   ├── runtime/
│   └── editor/
├── tools/
│   ├── cli/
│   ├── asset_importer/
│   ├── scene_validator/
│   └── profiler/
├── schemas/
│   ├── project.schema.json
│   ├── scene.schema.json
│   ├── prefab.schema.json
│   ├── asset_manifest.schema.json
│   └── material.schema.json
├── tests/
│   ├── unit/
│   ├── property/
│   ├── integration/
│   ├── rendering/
│   └── regression/
├── examples/
│   ├── hello_2d/
│   ├── topdown_2d/
│   └── hello_3d/
└── docs/
    ├── architecture.md
    ├── api_reference.md
    ├── project_format.md
    ├── scene_format.md
    ├── asset_pipeline.md
    ├── renderer.md
    ├── editor.md
    └── agent_workflow.md
```

The exact Blood workspace/package layout must follow the pinned toolchain. The tree above is a logical organization, not a claim about specific Blood package syntax.

---

## 4. Module specifications

### 4.1 Core (`engine/core`)

Responsibilities:

- Application and subsystem lifecycle contracts.
- Error/result types and stable error codes.
- Logging and log categories.
- Clock and time abstractions.
- Fixed-step scheduling support.
- Resource handle primitives where appropriate.
- Engine configuration and feature flags.
- Assertions and debug-only checks.

Requirements:

- No direct SDL or GPU calls.
- Avoid global mutable state. Where a singleton is unavoidable, document lifecycle and test implications.
- Errors must retain machine-readable codes and contextual fields.
- Resource destruction must be explicit and testable.

### 4.2 Math (`engine/math`)

Initial scope:

- `Vec2`, `Vec3`, optionally `Vec4`.
- `Mat3`, `Mat4`.
- Quaternion operations.
- Dot/cross products, normalization, interpolation.
- Transform composition and decomposition where feasible.
- AABB, sphere, ray, plane and frustum primitives as needed.

Requirements:

- Define numerical tolerances for tests.
- Handle zero-length normalization and degenerate inputs explicitly.
- Prefer pure functions and value types.
- Document matrix convention and coordinate system.

### 4.3 Platform (`engine/platform`)

Responsibilities:

- SDL3 initialization and shutdown.
- Window creation and lifecycle.
- Event polling and normalized event representation.
- Keyboard, mouse and controller event delivery.
- Timing and filesystem services where needed.
- Native application entry point and platform-specific setup.

Requirements:

- SDL types should not leak through general gameplay APIs.
- Wrap native handles with clear ownership and lifetime rules.
- Error paths must clean up partially initialized platform resources.
- Keep platform-specific code isolated by target.

### 4.4 Renderer API and backend (`engine/renderer`)

Shared renderer responsibilities:

- GPU device lifecycle.
- Frame begin/submit/present lifecycle.
- GPU buffer, texture, sampler, shader and pipeline resources.
- Resource handles and destruction.
- Render command submission.
- Render-state validation in debug builds.
- Resource lifetime and device-loss/error behavior where supported.

2D renderer initial scope:

- Orthographic camera.
- Textured sprites and colored primitives.
- Sprite batching.
- Layer/order sorting.
- Texture atlas support after the basic path works.
- Basic sprite animation.
- Tilemap rendering.
- Text rendering after core 2D output is stable.

3D renderer initial scope:

- Perspective camera.
- Vertex/index buffers and mesh draw path.
- Depth testing.
- Basic material abstraction.
- Basic unlit and lit shader paths.
- Directional and point lights as feasible.
- Frustum culling after correctness is established.
- Shadows are deferred beyond the minimum Alpha path if they threaten schedule.

Requirements:

- `render_api` must not expose SDL_GPU-specific structures.
- The NullRenderer must support headless tests and non-rendering workflows.
- 2D and 3D paths must share GPU resource management.
- Do not add a second real graphics backend during initial Alpha.
- Renderer operations must report invalid handles and resource state errors clearly.
- Avoid implicit GPU resource creation from arbitrary gameplay calls; prefer asset/resource loading and explicit render-resource lifecycle.

### 4.5 ECS (`engine/ecs`)

Initial scope:

- Entity ID with index and generation.
- Create/destroy entity.
- Add/remove/get component.
- Sparse-set component storage.
- Component queries/iteration.
- Entity validity checks.
- Deterministic iteration policy where required by tests.

Initial built-in component candidates:

- `Transform`
- `Sprite`
- `Mesh`
- `Camera2D`
- `Camera3D`
- `Light`
- `Collider2D`
- `Collider3D`
- `Rigidbody2D`
- `AudioSource`

Do not make every component mandatory or bake renderer implementation details into ECS storage. Component definitions should be data-oriented. System execution order must be explicit and documented.

### 4.6 Scene and prefab (`engine/scene`)

Responsibilities:

- Scene ownership and lifecycle.
- Entity hierarchy.
- Transform parent/child relationships.
- JSON serialization/deserialization.
- Prefab instantiation and overrides.
- Format versioning and migration hooks.

Requirements:

- Validate data before mutating a live scene where possible.
- Failed loads must not leave a partially corrupted scene.
- Preserve stable identifiers where specified.
- Unknown optional fields should follow an explicitly documented compatibility policy.
- Add round-trip serialization tests.

### 4.7 Assets (`engine/assets`)

Responsibilities:

- Asset manifest.
- Stable asset IDs.
- Source path mapping.
- Import metadata.
- Asset type validation.
- Dependency tracking.
- Runtime resource caching and handle resolution.
- Reload/invalidation hooks where safe.

Initial formats:

| Type | Initial formats |
|---|---|
| Images | PNG, JPEG |
| Audio | WAV; OGG if supported by selected audio path |
| 3D models | glTF 2.0 / GLB |
| Scenes | Versioned JSON |
| Prefabs | Versioned JSON |
| Materials | Versioned JSON |
| Fonts | TTF/OTF, deferred if needed |

Requirements:

- A logical ID is the reference used in scenes and runtime code.
- Source path changes must not force logical ID changes.
- Missing and malformed assets must produce stable error codes.
- Asset loading must distinguish metadata/import errors from runtime GPU upload errors.

### 4.8 Input (`engine/input`)

Responsibilities:

- Keyboard and mouse state.
- Gamepad state.
- Named action mapping.
- Pressed, held and released transitions.
- Configurable bindings.

Gameplay code should query named actions rather than raw SDL key constants. Input state transitions must be consistent across frames and testable with injected event sequences.

### 4.9 Audio (`engine/audio`)

Initial scope:

- Audio device lifecycle.
- Sound effect playback.
- Music playback.
- Volume and mute controls.
- Basic source/listener abstraction.
- Basic spatial attenuation if practical.

Audio must be optional so headless test execution does not fail when no audio device is available.

### 4.10 Physics (`engine/physics`)

2D initial scope:

- AABB overlap.
- Circle overlap.
- Basic collision response.
- Trigger overlap events.
- Raycasts.
- Simple broadphase (spatial grid or similarly small implementation).

3D initial scope:

- AABB and sphere queries.
- Raycasts.
- Basic overlap queries.
- No full rigidbody solver required for Alpha.

Physics algorithms should be testable independently from ECS and rendering. Runtime adapters may synchronize physics state with transform components.

### 4.11 Runtime (`engine/runtime`)

Responsibilities:

- Construct and own subsystem instances.
- Define initialization and shutdown order.
- Coordinate fixed-step simulation and rendering.
- Register and execute systems in explicit phases.
- Provide public game entry points.
- Offer a headless execution mode.

The runtime is the composition root. Individual subsystems must not secretly initialize unrelated subsystems.

### 4.12 Minimal editor (`engine/editor`)

The editor is a client of public runtime and scene APIs. It is not a second runtime and must not mutate private ECS or renderer internals.

Alpha editor scope:

- Main window and viewport.
- 2D/3D scene view.
- Scene hierarchy panel.
- Entity selection.
- Transform inspector.
- Basic component inspector for supported built-in components.
- Save/load scene.
- Play/stop using the runtime.
- Console/log panel.
- Basic asset browser if schedule permits.

Deferred:

- Visual scripting.
- Advanced undo/redo.
- Animation timelines and state machines.
- Material graph editor.
- Terrain tools.
- Complex prefab variant UX.

---

## 5. Agent team and ownership

Use five agents total: one orchestrator and four specialist agents. If the available model/runtime setup differs, preserve the ownership boundaries even if fewer agents execute the work.

### Agent 0 — Orchestrator / Architecture Owner

**Owns:** architecture, task decomposition, public API contracts, ADRs, integration, code review, release gates, and this plan.

Responsibilities:

- Maintain the backlog and dependency graph.
- Create or approve API contracts before parallel implementation.
- Assign tasks with explicit files/modules and acceptance criteria.
- Prevent overlapping edits to shared contracts.
- Review integration changes.
- Run the full validation pipeline before merging.
- Update docs and ADRs for accepted architecture changes.
- Keep scope under control.

The orchestrator should not become the default implementer for all unfinished tasks. Its primary work is coordination and integration.

### Agent 1 — Platform & Build

**Owns:** `engine/platform/`, SDL3 FFI/bindings, native application bootstrap, build configuration, `tools/cli/`, packaging and platform smoke tests.

Responsibilities:

- Blood toolchain pin and reproducible build.
- SDL3 initialization and native windowing.
- Event collection and normalized platform events.
- Native filesystem/time services where needed.
- CLI command infrastructure and JSON output foundation.
- Native target smoke tests and packaging.

Must not independently change renderer, ECS or scene public contracts.

### Agent 2 — Core & Data

**Owns:** `engine/core/`, `engine/math/`, `engine/ecs/`, `engine/scene/`, `engine/assets/`, and associated JSON schemas.

Responsibilities:

- Core types and error model.
- Math primitives and tests.
- Sparse-set ECS.
- Transform hierarchy.
- Scene/prefab serialization.
- Asset IDs, manifest and validation contracts.

Must not implement SDL or GPU internals. Coordinate resource handles with the graphics agent through approved contracts.

### Agent 3 — Graphics

**Owns:** `engine/renderer/`, GPU resource code, shader assets and rendering tests.

Responsibilities:

- Renderer API contract proposal.
- SDL_GPU backend.
- Shared GPU resource lifecycle.
- 2D renderer.
- 3D renderer.
- NullRenderer collaboration with core/runtime.
- Rendering diagnostics and regression capture support.

Must not depend directly on private ECS storage. Consume render packets or documented public component views supplied by runtime adapters.

### Agent 4 — Runtime, Gameplay Systems & QA

**Owns:** `engine/input/`, `engine/audio/`, `engine/physics/`, `engine/runtime/`, `engine/editor/`, tests and examples not otherwise owned.

Responsibilities:

- Input actions and state transitions.
- Audio API and playback integration.
- Physics primitives and runtime adapters.
- Runtime composition and system scheduling.
- Minimal editor.
- Integration tests and example games.

This agent has a broad remit. Assign work sequentially: input, then physics/audio, then runtime integration, then editor, then final examples/QA. Do not overload it with all tasks simultaneously.

### 5.1 Ownership rules

- Each task has one directly responsible agent.
- Other agents may review or contribute only after coordination.
- One agent owns a module's implementation at a time.
- Public API changes require orchestrator approval.
- Shared schema changes require review from Core & Data plus the orchestrator.
- Renderer contract changes require review from Graphics, Runtime and the orchestrator.
- Platform/FFI changes require review from Platform & Build and the orchestrator.
- The owner of a module is responsible for its tests and documentation.

---

## 6. Parallel work and integration policy

### 6.1 Work strategy

Use small tasks and short-lived branches. Prefer sequential integration over long-running branches that accumulate incompatible assumptions.

Recommended branch pattern:

```text
main
├── feat/BE-004-sdl3-window
├── feat/BE-020-math-vectors
├── feat/BE-024-ecs-entity-id
└── feat/BE-050-renderer-contract
```

Branch names should include the task ID. Do not have multiple agents edit the same files simultaneously.

### 6.2 Before implementation

For every task, the assigned agent must:

1. Read `AGENTS.md`, this plan, relevant ADRs and module documentation.
2. Inspect existing code before editing.
3. Confirm dependencies are complete.
4. Identify the exact files/modules expected to change.
5. State the interface assumptions it relies on.
6. Ask the orchestrator to resolve any conflict with an existing contract before coding.

### 6.3 During implementation

- Keep changes scoped to the assigned task.
- Do not perform unrelated refactors.
- Add tests with the implementation, not as a later cleanup task.
- Do not add dependencies without approval.
- Do not leave placeholder functions that silently report success.
- Use explicit TODOs only when tied to a tracked backlog item.
- Avoid unsafe pointer use outside the FFI/platform boundary.
- Avoid hidden global state and implicit initialization.
- Update examples when public APIs change.

### 6.4 Before integration

The agent must provide:

- Summary of implementation.
- Files changed.
- Public APIs/types introduced or changed.
- Tests added and commands executed.
- Build/test results.
- Known limitations.
- Any migration or compatibility concerns.

The orchestrator should integrate only after the task's acceptance criteria pass.

### 6.5 API change protocol

If an agent discovers that an API contract is insufficient:

1. Stop changes that depend on the proposed redesign.
2. Write a short proposal describing the problem and alternatives.
3. Identify affected modules and existing tasks.
4. Let the orchestrator choose or request an ADR.
5. Update the contract before dependent agents proceed.

Agents must not silently create competing APIs for the same responsibility.

---

## 7. Backlog conventions

Every backlog item has:

- **ID:** Stable identifier, for example `BE-004`.
- **Owner:** One agent.
- **Priority:** P0, P1 or P2.
- **Dependencies:** Other task IDs that must be complete.
- **Deliverable:** Concrete code, schema, test or documentation output.
- **Acceptance criteria:** Observable conditions for completion.

### Priority definitions

- **P0 — Critical:** Blocks a milestone or required for the Alpha's core path.
- **P1 — Required:** Needed for the planned Alpha but may follow the core vertical slice.
- **P2 — Deferred:** Useful, but not necessary to ship the initial Alpha.

A task is not complete merely because code was written. It is complete when its acceptance criteria pass and the owner has supplied validation evidence.

---

## 8. Implementation backlog

### EPIC 00 — Repository and technology validation

**Goal:** Prove that the chosen Blood + SDL3 + SDL_GPU native stack is viable before building the engine around it.

| ID | Task | Owner | Priority | Dependencies | Acceptance criteria |
|---|---|---|---|---|---|
| BE-001 | Initialize repository and Blood workspace | Platform | P0 | — | Clean checkout builds a minimal Blood program using documented commands. |
| BE-002 | Pin compiler and dependency versions | Platform | P0 | BE-001 | Toolchain version and dependency state are recorded and reproducible. |
| BE-003 | Establish FFI and native linking conventions | Platform | P0 | BE-002 | A minimal external C call compiles, links and runs; conventions are documented. |
| BE-004 | Integrate SDL3 initialization | Platform | P0 | BE-003 | SDL initializes and shuts down cleanly; failures have useful diagnostics. |
| BE-005 | Create native window and event loop | Platform | P0 | BE-004 | Window opens, events are polled, close event exits cleanly. |
| BE-006 | Initialize SDL_GPU and present a frame | Graphics | P0 | BE-005 | GPU device and swapchain work on the primary development target; clean shutdown passes. |
| BE-007 | Prove shader and textured 2D rendering | Graphics | P0 | BE-006 | A textured quad renders correctly using the chosen shader workflow. |
| BE-008 | Prove depth-tested 3D rendering | Graphics | P0 | BE-006 | A 3D mesh renders with a working depth buffer. |
| BE-009 | Add initial CI build/smoke-test pipeline | Platform | P0 | BE-001, BE-005 | CI builds the minimal application and runs available smoke tests. |
| BE-010 | Record feasibility report and target limitations | Orchestrator | P0 | BE-007, BE-008, BE-009 | Report documents target OS, GPU, shader, compiler and FFI constraints; go/no-go decision recorded. |

**Milestone M0 gate:** A native Blood application can open a window, render a textured 2D object and a depth-tested 3D object, process input events, and shut down cleanly.

Do not expand renderer scope until M0 passes.

### EPIC 01 — Core runtime foundation

**Goal:** Establish predictable lifecycle, timing, error handling and headless execution.

| ID | Task | Owner | Priority | Dependencies | Acceptance criteria |
|---|---|---|---|---|---|
| BE-011 | Implement application lifecycle contract | Core | P0 | BE-010 | Initialization, run and shutdown phases are explicit and tested. |
| BE-012 | Implement fixed-step game loop | Core | P0 | BE-011 | Fixed update uses an accumulator; catch-up is bounded; tests cover timing edge cases. |
| BE-013 | Implement clock and time APIs | Core | P0 | BE-011 | Time source can be substituted in tests; delta/time units are documented. |
| BE-014 | Implement error/result model and stable codes | Core | P0 | BE-011 | Errors carry code, message and optional structured context. |
| BE-015 | Implement logging categories and sinks | Core | P0 | BE-014 | Logs support levels/categories and are testable without terminal output assumptions. |
| BE-016 | Implement engine configuration | Core | P1 | BE-011 | Configuration has defaults, validation and clear error reporting. |
| BE-017 | Define typed resource-handle primitives | Core | P0 | BE-014 | Handles detect invalid/stale use; ownership semantics are documented. |
| BE-018 | Implement NullRenderer | Graphics | P0 | BE-010, BE-017 | Runtime can initialize and execute headlessly without creating a GPU device. |
| BE-019 | Add headless runtime mode | Runtime/QA | P1 | BE-011, BE-018 | A test project can execute update logic without a window or GPU. |

### EPIC 02 — Math and ECS

**Goal:** Provide stable data structures and entity/component storage for all engine systems.

| ID | Task | Owner | Priority | Dependencies | Acceptance criteria |
|---|---|---|---|---|---|
| BE-020 | Implement Vec2 and Vec3 | Core | P0 | BE-011 | Arithmetic, dot, cross (where defined), length and normalization tests pass. |
| BE-021 | Implement Mat3 and Mat4 | Core | P0 | BE-020 | Matrix operations and documented convention tests pass. |
| BE-022 | Implement quaternion operations | Core | P1 | BE-020, BE-021 | Rotation, composition and normalization tests pass. |
| BE-023 | Implement transform math | Core | P0 | BE-020, BE-021 | Translation, rotation, scale and composition behave as documented. |
| BE-024 | Implement entity ID and generation system | Core | P0 | BE-017 | Destroyed entity handles cannot resolve after slot reuse. |
| BE-025 | Implement sparse-set component storage | Core | P0 | BE-024 | Add/remove/get operations pass correctness and randomized property tests. |
| BE-026 | Implement entity lifecycle | Core | P0 | BE-024, BE-025 | Create/destroy and component cleanup work under repeated stress. |
| BE-027 | Implement component queries and iteration | Core | P0 | BE-025 | Queries return correct entities and have documented iteration semantics. |
| BE-028 | Implement Transform component and hierarchy | Core | P0 | BE-023, BE-026 | Parent/child transforms compose correctly; cycles and invalid parents are rejected. |
| BE-029 | Implement explicit system schedule | Runtime/QA | P0 | BE-027 | System order is registered and testable; no hidden ordering assumptions. |

### EPIC 03 — Scene and asset infrastructure

**Goal:** Make projects, scenes and assets structured, versioned and agent-editable.

| ID | Task | Owner | Priority | Dependencies | Acceptance criteria |
|---|---|---|---|---|---|
| BE-030 | Define project JSON schema | Core | P0 | BE-001 | Schema is versioned, documented and has valid/invalid fixtures. |
| BE-031 | Define scene JSON schema | Core | P0 | BE-026, BE-028 | Schema supports entities, components, hierarchy and format version. |
| BE-032 | Implement scene serialization | Core | P0 | BE-031 | Scene state serializes deterministically for supported component types. |
| BE-033 | Implement scene deserialization | Core | P0 | BE-031, BE-032 | Valid scenes load; invalid scenes return structured errors without corrupting live state. |
| BE-034 | Persist hierarchy and stable entity references | Core | P0 | BE-028, BE-033 | Parent/child relationships survive round-trip serialization. |
| BE-035 | Define prefab JSON schema and instantiation | Core | P1 | BE-031, BE-033 | Prefab can instantiate a repeatable entity hierarchy. |
| BE-036 | Define asset manifest schema | Core | P0 | BE-030 | Manifest validates IDs, types and source declarations. |
| BE-037 | Implement stable asset identifier registry | Core | P0 | BE-036 | Scenes resolve logical IDs independently from source path names. |
| BE-038 | Implement image import/validation | Core | P0 | BE-036 | PNG/JPEG metadata is validated and malformed images produce structured errors. |
| BE-039 | Implement glTF/GLB import/validation | Core | P1 | BE-036 | A sample model imports into documented mesh/material data. |
| BE-040 | Implement runtime resource cache | Core + Graphics | P1 | BE-017, BE-037, BE-038 | Repeated asset requests reuse a resource; eviction/release behavior is tested. |
| BE-041 | Implement asset dependency validation | Core | P1 | BE-037 | Missing and incompatible asset references are reported before runtime. |

### EPIC 04 — Rendering

**Goal:** Deliver functional 2D and 3D rendering through one shared resource and frame architecture.

#### Shared renderer

| ID | Task | Owner | Priority | Dependencies | Acceptance criteria |
|---|---|---|---|---|---|
| BE-050 | Define backend-independent renderer API | Graphics | P0 | BE-010, BE-017, BE-020, BE-021 | API covers device/frame/resource lifecycle without SDL_GPU types in public signatures. |
| BE-051 | Implement GPU device lifecycle | Graphics | P0 | BE-050 | Device creation/destruction and failure cleanup pass smoke tests. |
| BE-052 | Implement GPU buffers | Graphics | P0 | BE-051 | Vertex/index buffer creation, update policy and destruction are tested. |
| BE-053 | Implement GPU textures and samplers | Graphics | P0 | BE-051 | Texture upload, sampling and cleanup work. |
| BE-054 | Implement shader/pipeline resources | Graphics | P0 | BE-051 | Shader/pipeline loading failures are reported with context. |
| BE-055 | Implement render frame/command submission | Graphics | P0 | BE-052, BE-053, BE-054 | Frame acquire, command encoding, submit and present work reliably. |
| BE-056 | Implement render resource lifetime validation | Graphics | P0 | BE-052, BE-053 | Stale/double-destroyed resources are detected in debug/test builds. |

#### 2D renderer

| ID | Task | Owner | Priority | Dependencies | Acceptance criteria |
|---|---|---|---|---|---|
| BE-060 | Implement 2D orthographic camera | Graphics | P0 | BE-050, BE-020, BE-021 | Camera projection and viewport resize tests pass. |
| BE-061 | Implement sprite draw path | Graphics | P0 | BE-053, BE-054, BE-060 | A textured sprite draws at expected position, scale and rotation. |
| BE-062 | Implement basic sprite batching | Graphics | P0 | BE-061 | Multiple compatible sprites can be submitted in a batch; output matches reference. |
| BE-063 | Implement sorting layers/order | Graphics | P1 | BE-062 | Draw ordering is deterministic and tested. |
| BE-064 | Implement texture atlas support | Graphics | P1 | BE-061 | Sprite regions render correctly from an atlas. |
| BE-065 | Implement basic sprite animation data | Runtime/QA | P1 | BE-061 | Animation advances using fixed update and selects expected frames. |
| BE-066 | Implement tilemap rendering | Graphics | P1 | BE-062, BE-063 | A tilemap sample renders with documented coordinate and layer rules. |
| BE-067 | Implement basic text rendering | Graphics | P1 | BE-061 | Text is readable, resource-managed and tested with a sample font. |

#### 3D renderer

| ID | Task | Owner | Priority | Dependencies | Acceptance criteria |
|---|---|---|---|---|---|
| BE-070 | Implement perspective camera | Graphics | P0 | BE-050, BE-020, BE-021 | Projection, view matrix and resize behavior are tested. |
| BE-071 | Implement mesh vertex/index draw path | Graphics | P0 | BE-052, BE-054, BE-070 | A static mesh renders correctly with depth testing. |
| BE-072 | Integrate imported glTF mesh resources | Graphics | P1 | BE-039, BE-071 | Example GLB renders with correct vertex/index data. |
| BE-073 | Implement basic material abstraction | Graphics | P1 | BE-054, BE-071 | Material data binds documented shader parameters and textures. |
| BE-074 | Implement depth buffer and depth testing | Graphics | P0 | BE-051, BE-071 | Occlusion behaves correctly in overlapping mesh test. |
| BE-075 | Implement directional lighting | Graphics | P1 | BE-073 | Basic lit mesh sample renders predictably. |
| BE-076 | Implement point lighting | Graphics | P1 | BE-075 | Point-light contribution is validated by a sample scene. |
| BE-077 | Implement frustum culling | Graphics | P1 | BE-070, BE-071 | Out-of-frustum objects are culled without visible false negatives in tests. |
| BE-078 | Evaluate basic shadow support | Graphics | P2 | BE-075 | Technical evaluation and decision; implementation only if Alpha schedule allows. |

### EPIC 05 — Gameplay systems

**Goal:** Provide essential game-facing services without coupling gameplay code to SDL internals.

#### Input

| ID | Task | Owner | Priority | Dependencies | Acceptance criteria |
|---|---|---|---|---|---|
| BE-080 | Implement keyboard state | Runtime/QA | P0 | BE-005 | Key state and transition tests pass with injected events. |
| BE-081 | Implement mouse state | Runtime/QA | P1 | BE-005 | Position, buttons and wheel state are exposed consistently. |
| BE-082 | Implement gamepad support | Runtime/QA | P1 | BE-005 | Connected controller input maps to normalized gamepad state. |
| BE-083 | Implement named action mapping | Runtime/QA | P0 | BE-080, BE-081 | Actions can map to one or more physical inputs through configuration. |
| BE-084 | Implement pressed/held/released transitions | Runtime/QA | P0 | BE-083 | Transitions are consistent and do not repeat incorrectly across frames. |

#### Physics

| ID | Task | Owner | Priority | Dependencies | Acceptance criteria |
|---|---|---|---|---|---|
| BE-085 | Implement 2D AABB overlap | Runtime/QA | P0 | BE-020 | Edge and overlap cases are covered by tests. |
| BE-086 | Implement 2D circle overlap | Runtime/QA | P0 | BE-020 | Touching, separated and overlapping cases are tested. |
| BE-087 | Implement basic 2D collision response | Runtime/QA | P1 | BE-085, BE-086 | Basic response prevents expected static-body penetration in sample tests. |
| BE-088 | Implement 2D triggers | Runtime/QA | P1 | BE-085, BE-086 | Enter/stay/exit events are generated correctly. |
| BE-089 | Implement 2D raycasts | Runtime/QA | P1 | BE-085, BE-086 | Hit result includes stable entity/shape identity and distance. |
| BE-090 | Implement 3D bounds queries | Runtime/QA | P1 | BE-020 | AABB/sphere overlap queries pass geometric tests. |
| BE-091 | Implement 3D raycasts | Runtime/QA | P1 | BE-090 | Ray hit/miss and nearest-hit ordering are correct. |
| BE-092 | Implement simple broadphase | Runtime/QA | P1 | BE-085, BE-086 | Broadphase reduces candidate pairs and never drops true overlaps in property tests. |

#### Audio

| ID | Task | Owner | Priority | Dependencies | Acceptance criteria |
|---|---|---|---|---|---|
| BE-093 | Implement optional audio device lifecycle | Runtime/QA | P1 | BE-004 | Audio failure does not prevent headless or silent runtime use. |
| BE-094 | Implement sound effect playback | Runtime/QA | P1 | BE-093 | A sample sound can play, stop and release. |
| BE-095 | Implement music playback | Runtime/QA | P1 | BE-093 | A supported music file can start, stop and loop. |
| BE-096 | Implement master/channel volume controls | Runtime/QA | P1 | BE-094 | Volume/mute behavior is testable. |
| BE-097 | Implement basic audio source/listener abstraction | Runtime/QA | P2 | BE-094 | API is backend independent; spatial attenuation is documented if implemented. |

### EPIC 06 — Agent-first CLI and developer tools

**Goal:** Allow an agent to create, validate, build, run, inspect and test a project without relying on a GUI.

| ID | Task | Owner | Priority | Dependencies | Acceptance criteria |
|---|---|---|---|---|---|
| BE-100 | Implement `bloodengine new` | Platform | P0 | BE-001, BE-030 | Creates a valid project from a template and reports its path. |
| BE-101 | Implement `bloodengine build` | Platform | P0 | BE-002, BE-009 | Builds a project and returns correct exit status. |
| BE-102 | Implement `bloodengine run` | Platform | P0 | BE-101, BE-011 | Runs a project with configurable runtime options. |
| BE-103 | Implement `bloodengine test` | Platform | P0 | BE-009, BE-019 | Runs project tests and returns structured summary. |
| BE-104 | Implement `bloodengine check` | Platform | P0 | BE-101 | Performs project/source checks without launching a game. |
| BE-105 | Implement `bloodengine validate` | Platform | P0 | BE-031, BE-036, BE-041 | Validates project, scenes, references and supported assets. |
| BE-106 | Implement `bloodengine inspect` | Platform | P0 | BE-033, BE-037 | Inspects project, scene, entity or asset and emits structured output. |
| BE-107 | Implement `bloodengine capture` | Platform + Graphics | P1 | BE-102, BE-055 | Captures a requested frame or viewport with documented output path. |
| BE-108 | Implement `bloodengine profile` | Platform + Runtime | P1 | BE-102, BE-029 | Emits frame timing and runtime counters in a documented format. |
| BE-109 | Implement JSON diagnostics format | Platform + Core | P0 | BE-014 | Errors include stable code, severity, message, file and structured context where available. |
| BE-110 | Implement scene inspection output | Platform + Core | P0 | BE-033 | Lists entities, components and hierarchy deterministically. |
| BE-111 | Implement asset inspection output | Platform + Core | P1 | BE-037 | Lists asset IDs, types, source mappings and validation state. |
| BE-112 | Write agent workflow and API documentation | Orchestrator + all owners | P0 | First public APIs | Agent docs include commands, examples, error recovery and module boundaries. |

CLI requirements:

- Every command has documented arguments and exit codes.
- Commands support `--format json` where output is meaningful.
- Standard output is for command results; standard error is for diagnostics/human logs, unless the JSON contract explicitly defines otherwise.
- JSON output must be valid on success and failure.
- Do not require an agent to parse colored terminal output.
- Error codes must be stable and documented.
- Commands must not silently modify project files unless the command name and documentation make the mutation explicit.

### EPIC 07 — Minimal editor

**Goal:** Provide a small scene inspection/editing UI without making the editor a prerequisite for game development.

| ID | Task | Owner | Priority | Dependencies | Acceptance criteria |
|---|---|---|---|---|---|
| BE-120 | Create editor application shell | Runtime/QA | P1 | BE-005, BE-011 | Editor opens and shuts down using the platform/runtime APIs. |
| BE-121 | Implement scene viewport | Graphics + Runtime | P1 | BE-060, BE-070, BE-120 | Viewport displays 2D and 3D scenes. |
| BE-122 | Implement scene hierarchy panel | Runtime/QA | P1 | BE-033, BE-120 | Displays hierarchy and updates after scene changes. |
| BE-123 | Implement entity selection | Runtime/QA | P1 | BE-122 | Viewport/hierarchy selection resolves a valid entity handle. |
| BE-124 | Implement transform inspector | Runtime/QA | P1 | BE-028, BE-123 | Transform changes update the selected entity and can be saved. |
| BE-125 | Implement basic component inspector | Runtime/QA | P1 | BE-123 | Supported built-in component fields can be inspected/edited safely. |
| BE-126 | Implement play/stop controls | Runtime/QA | P1 | BE-102, BE-120 | Play starts runtime; stop returns to editor without corrupting the edit scene. |
| BE-127 | Integrate scene save/load | Runtime/QA | P1 | BE-032, BE-033, BE-124 | Scene changes round-trip correctly. |
| BE-128 | Implement basic asset browser | Runtime/QA | P2 | BE-037, BE-120 | Lists known assets and reports broken references. |
| BE-129 | Evaluate undo/redo | Runtime/QA | P2 | BE-124, BE-127 | Proposal and scope decision; implement only if schedule permits. |

### EPIC 08 — QA, examples and Alpha release

**Goal:** Verify the engine end-to-end and provide working proof projects.

| ID | Task | Owner | Priority | Dependencies | Acceptance criteria |
|---|---|---|---|---|---|
| BE-130 | Create core unit test suite | Each module owner | P0 | Module implementations | Core public functions have meaningful unit tests. |
| BE-131 | Add ECS property tests | Core | P0 | BE-024 to BE-027 | Randomized create/destroy/add/remove sequences preserve invariants. |
| BE-132 | Add scene serialization regression tests | Core | P0 | BE-032 to BE-034 | Golden fixtures load/save correctly and invalid files fail safely. |
| BE-133 | Add resource lifecycle stress tests | Graphics + Core | P0 | BE-017, BE-040, BE-056 | Repeated load/release/scene transition cycles do not leak or reuse stale handles. |
| BE-134 | Add rendering regression tests | Graphics | P0 | BE-061, BE-071 | Reference scenes render within documented image tolerance on supported CI targets. |
| BE-135 | Add headless integration suite | Runtime/QA | P0 | BE-019, BE-029, BE-103 | Core game logic and scene tests execute without display/GPU/audio dependencies. |
| BE-136 | Add memory stress tests | Runtime/QA | P1 | BE-133 | Long-running and repeated-scene tests report stable resource counts. |
| BE-137 | Add profiler counters | Runtime/QA + Graphics | P1 | BE-108 | Reports update time, render time and available draw/resource counters. |
| BE-138 | Build complete 2D example game | Runtime/QA | P0 | Core runtime, scene, renderer, input, physics | A small playable game demonstrates scene loading, input, sprites, collision and audio where available. |
| BE-139 | Build complete 3D example game | Runtime/QA | P0 | Core runtime, scene, 3D renderer, input | A small playable 3D project demonstrates camera, mesh, materials and input. |
| BE-140 | Implement release packaging | Platform | P1 | BE-101, BE-102 | Clean release build can be packaged and run on supported target OS. |
| BE-141 | Complete Alpha documentation and release notes | Orchestrator + owners | P0 | BE-112, BE-138, BE-139 | Getting started, API, CLI, limitations and examples are documented. |

---

## 9. Milestones and release gates

Schedule estimates assume intensive development with parallel agents and a functioning Blood toolchain. They are planning estimates, not guarantees. Re-estimate after M0.

| Milestone | Indicative timing | Scope | Exit gate |
|---|---:|---|---|
| M0 — Feasibility | Weeks 1–2 | Blood, FFI, SDL3, SDL_GPU, 2D and 3D smoke tests | BE-010 approved; both rendering paths demonstrated. |
| M1 — Runtime foundation | Weeks 3–4 | Core, math baseline, platform, loop, handles, headless path | Empty project builds, runs and shuts down reliably. |
| M2 — ECS and data | Weeks 5–7 | ECS, transforms, scenes, schemas, asset IDs | Agent-generated scene loads and validates without editor. |
| M3 — Graphics and gameplay | Weeks 8–10 | 2D renderer, 3D renderer, input, basic physics/audio | Separate 2D and 3D prototypes are playable. |
| M4 — Agent tools and editor | Weeks 11–14 | CLI, diagnostics, validator, capture, minimal editor | Agent can create, build, run, inspect and test a project. |
| M5 — Stabilization | Weeks 15–18 | Regression tests, examples, packaging, docs | Alpha checklist passes on declared supported targets. |

### 9.1 Milestone rules

- A milestone is not complete because its calendar window ended.
- The orchestrator records evidence for every exit gate.
- A failed gate creates a blocking issue and a revised schedule.
- Do not start downstream work that assumes an unpassed gate unless the orchestrator explicitly authorizes a temporary spike.
- Keep the project buildable on the main branch at all times after M0.

---

## 10. Public API and data-format principles

### 10.1 API design

- Prefer one obvious way to perform a common operation.
- Use consistent naming and error conventions across modules.
- Keep public APIs small and documented.
- Make ownership and lifetimes explicit.
- Avoid exposing native library types to game code.
- Do not expose internal storage layouts as public contracts.
- Provide examples for all public APIs intended for game developers.
- Separate configuration from runtime mutation where practical.

### 10.2 Project and scene data

All serialized formats must:

- Include a format version.
- Have a schema.
- Define required and optional fields.
- Define unknown-field behavior.
- Produce file/field-level validation errors.
- Have valid and invalid fixtures.
- Have migration tests when a version changes.

Illustrative scene shape (not a finalized schema):

```json
{
  "version": 1,
  "name": "MainScene",
  "entities": [
    {
      "name": "Player",
      "components": {
        "Transform": {
          "position": [0.0, 0.0, 0.0],
          "rotation": [0.0, 0.0, 0.0, 1.0],
          "scale": [1.0, 1.0, 1.0]
        },
        "Sprite": {
          "asset": "player_texture"
        }
      }
    }
  ]
}
```

Do not treat this example as final until BE-031 defines the schema and coordinate conventions.

### 10.3 Error contract

Errors should be actionable and machine-readable. An illustrative JSON diagnostic:

```json
{
  "success": false,
  "command": "validate",
  "errors": [
    {
      "code": "ASSET_NOT_FOUND",
      "severity": "error",
      "file": "scenes/main.json",
      "entity": "Player",
      "component": "Sprite",
      "asset": "player_texture",
      "message": "The referenced asset ID could not be resolved.",
      "suggestion": "Check the asset manifest and the asset ID spelling."
    }
  ]
}
```

The final schema must be defined in documentation and validated with fixtures. Do not vary field names between CLI commands without a documented reason.

---

## 11. Quality gates and performance targets

Targets below are initial engineering goals, not guaranteed performance claims. Benchmark on named hardware and retain benchmark results with the test report.

| Area | Initial target or policy |
|---|---|
| Simulation | 60 Hz fixed timestep by default; bounded catch-up |
| Frame pacing | Measure update and render time separately |
| Idle runtime overhead | Target below 2 ms/frame on a named reference machine; profile before enforcing |
| 2D rendering | Stress test 10,000 simple sprites; report batching and frame time |
| 3D rendering | Stress test 100,000 basic mesh instances as a later scalability test; do not promise a frame rate |
| ECS | Benchmark iteration and component mutation independently |
| Resource management | No stale-handle resolution; no leaks in repeated scene transition tests |
| Scene loading | Validate before applying; malformed input cannot corrupt runtime state |
| Headless testing | No GPU, window or physical audio-device requirement for core tests |
| CLI | Stable exit codes and valid machine-readable diagnostics |
| Reproducibility | Pinned toolchain and documented build steps |

### 11.1 Required test categories

- Unit tests for pure functions and data structures.
- Property tests for ECS and geometric invariants.
- Integration tests across subsystem boundaries.
- Serialization round-trip and invalid-input tests.
- Rendering regression tests where CI hardware permits.
- Resource lifecycle and stress tests.
- CLI contract tests, including malformed input and failure exit codes.
- End-to-end example project build/run tests.

### 11.2 Definition of Done

A task is complete only when all applicable conditions are met:

- Implementation matches its approved contract.
- Code compiles with the pinned Blood toolchain.
- Tests are added and pass.
- Error paths and resource cleanup are handled.
- No unrelated files or APIs were changed.
- Documentation/examples are updated for public-facing changes.
- Formatting and static checks pass where configured.
- The agent reports commands run and known limitations.
- The orchestrator has reviewed and integrated the change.

---

## 12. Risk register

| Risk | Impact | Mitigation | Owner |
|---|---|---|---|
| Blood compiler/API instability | High | Pin compiler, isolate FFI, smoke tests, dedicated upgrade branches | Platform + Orchestrator |
| SDL_GPU shader/backend complexity | High | Prove shaders and targets in M0 before renderer expansion | Graphics |
| Native ABI/FFI mistakes | High | Small binding layer, explicit ownership, interop tests | Platform |
| Parallel API drift | High | Contracts first, single module owner, orchestrator approval | Orchestrator |
| ECS/scene schema mismatch | Medium/High | Define component serialization contract before editor work | Core |
| Resource lifetime bugs | High | Typed handles, generation checks, lifecycle stress tests | Core + Graphics |
| Editor scope expansion | Medium | Strict minimal scope; defer nonessential UX features | Runtime/QA |
| Performance optimization too early | Medium | Establish benchmarks and optimize measured bottlenecks | All owners |
| Platform parity assumptions | High | Declare tested OS/compiler/GPU combinations explicitly | Platform |
| Overloaded Runtime/QA agent | High | Sequence input, physics/audio, integration, editor, QA | Orchestrator |

---

## 13. Immediate execution order

The first work should be executed in this order:

1. **BE-001 to BE-003:** repository, pinned Blood toolchain and FFI conventions.
2. **BE-004 to BE-005:** SDL3 initialization, native window and events.
3. **BE-006 to BE-008:** SDL_GPU, 2D textured draw, 3D depth-tested draw.
4. **BE-009 to BE-010:** CI and feasibility decision.
5. **BE-011 to BE-019:** core runtime, timing, errors, handles, NullRenderer and headless mode.
6. **BE-020 to BE-029:** math, ECS, transform hierarchy and system scheduling.
7. **BE-030 to BE-041:** schemas, scenes, assets and import validation.
8. **BE-050 onward:** full renderer, gameplay systems, tools, editor and examples according to dependencies.

### First vertical slice

The first meaningful engine deliverable should be a tiny 2D project that:

1. Is created using `bloodengine new`.
2. Contains one scene and one sprite asset.
3. Loads the scene through the runtime.
4. Renders the sprite.
5. Reads a named input action.
6. Moves the sprite using fixed-step update.
7. Can be built and validated through CLI commands.
8. Produces actionable JSON diagnostics when the asset reference is deliberately broken.

After the 2D slice works, add a similarly small 3D slice using the shared resource and frame infrastructure.

---

## 14. Instructions for coding agents

Every coding agent working in this repository must follow these rules.

### Mandatory startup procedure

1. Read `AGENTS.md` and this document in full before implementation.
2. Read the relevant module docs and ADRs.
3. Inspect the actual repository state; do not assume this plan describes code that already exists.
4. Check the pinned Blood compiler version and run the current baseline build/test commands.
5. Find the task ID assigned by the orchestrator.
6. Verify dependencies and ownership before editing.

### Mandatory implementation behavior

- Implement only the assigned task unless the orchestrator expands scope.
- Follow existing code conventions and pinned Blood syntax.
- Do not invent external APIs or package functions; verify them in the checked-in toolchain/docs.
- Do not silently add third-party dependencies.
- Do not silently change public APIs, schemas or coordinate conventions.
- Do not implement speculative abstractions without a concrete consumer.
- Keep FFI and unsafe/native pointer operations isolated.
- Make failures explicit; never return success after a failed operation.
- Include tests for success, failure and cleanup paths.
- Update docs and examples when public behavior changes.
- Keep changes small enough to review and integrate independently.

### Required completion report

When a task is ready for review, report:

```text
Task: BE-XXX
Owner: Agent N
Status: Ready for review

Summary:
- ...

Files changed:
- ...

Public API/schema changes:
- ...

Validation performed:
- Command: ...
  Result: PASS/FAIL

Acceptance criteria:
- [x] ...
- [x] ...

Known limitations:
- ...

Follow-up tasks or blockers:
- ...
```

If a test could not be run, state why. Do not claim it passed.

---

## 15. Alpha acceptance checklist

The orchestrator must verify each item before tagging an Alpha release.

- [ ] A native Blood project can be created through the CLI.
- [ ] The project builds and runs from a clean checkout using the documented toolchain.
- [ ] SDL3 windowing and event processing work on every declared supported target.
- [ ] The runtime supports fixed-step simulation and clean shutdown.
- [ ] ECS entity and component lifecycle tests pass.
- [ ] Transform hierarchy works and is serializable.
- [ ] Scenes save and load using versioned JSON.
- [ ] Assets resolve through stable logical IDs.
- [ ] Missing or malformed assets produce actionable diagnostics.
- [ ] The engine renders sprites and basic 2D scenes.
- [ ] The engine renders 3D meshes with depth testing and basic materials/lighting.
- [ ] Input actions work independently of raw SDL key codes.
- [ ] Basic audio works when available and remains optional in headless mode.
- [ ] Basic 2D collision and 3D collision queries work.
- [ ] The minimal editor can inspect and modify supported scene data.
- [ ] The CLI exposes JSON diagnostics and scene/asset inspection.
- [ ] Headless tests run without a GPU or physical audio device.
- [ ] A complete 2D example game builds and runs.
- [ ] A complete 3D example game builds and runs.
- [ ] Regression, resource lifecycle and integration test suites pass.
- [ ] Getting-started, API, CLI, project-format and agent-workflow docs are complete.
- [ ] Known limitations and tested platform combinations are published.

---

## 16. Final engineering principle

BloodEngine succeeds when an AI coding agent can reliably create, modify, build, run, inspect and test a small game using Blood source code, structured project files, documentation and the CLI — without needing to operate the visual editor.

**The runtime, API contracts, developer tooling and automated verification are the product. The editor is a convenience layer.**

---

## 17. Task board (maintained by Agent 0)

**Last updated:** 2026-12-30 (integration batch `ec8e502`: assets manifest/registry, input system, 2D sprite path, platform service + test backend; 185/185 VM tests)
**Current milestone:** M0 — Feasibility (Stage A) **and** M1-track pure-logic foundation (explicitly authorized by Agent 0 while native toolchain/SDL3 are unavailable)
**Toolchain state:** Blood 0.0.27 pinned and verified for `blood check`, `blood lint`, `blood test --engine vm`. Native builds are blocked: Clang/MSVC/Windows SDK and SDL3 are not installed on the build machine. See `AGENTS.md` and `docs/setup.md`.
**Verified workspace baseline (`ec8e502`):** `blood check` PASS, `blood lint` 0 findings, `blood test --engine vm` 185/185 passed (core 37, math 9, ecs 5, scene 10, assets 12, cli 17, physics2d 18, physics3d 11, platform 18, input 9, render_api 15, render_camera 11, render_sprite 4, runtime 9). VM-only verification; no native/GPU claim.
**Specialist sessions:** Agent 1–4 are active persistent sessions. Free-model routes were exhausted/unreachable; sessions now run on the paid `deepseek/deepseek-flash` route per project-owner instruction.

### Milestone status

| Milestone | Status | Gate evidence |
|---|---|---|
| M0 — Feasibility | IN PROGRESS — blocked on host prerequisites | No BE-010 report yet. Contracts: `docs/contracts/m0_spike_contract.md`. |
| M1 — Runtime foundation | NOT STARTED | Requires M0 gate. |
| M2 — ECS and data | NOT STARTED | Requires M1. |
| M3 — Graphics and gameplay | NOT STARTED | Requires M2. |
| M4 — Agent tools and editor | NOT STARTED | Requires M3. |
| M5 — Stabilization | NOT STARTED | Requires M4. |

### Stage A / M1-track assignments (current round)

| Task | Owner | Priority | Dependencies | Status | Deliverable / blocker |
|---|---|---|---|---|---|
| M0-BOOTSTRAP | Agent 0 | P0 | — | DONE | `AGENTS.md`, `ADR/0001`–`0004`, `docs/contracts/m0_spike_contract.md`, task board, git repo, GitHub remote `origin` (`IAmTheParsifal/BloodEngine`), E:-only storage rule. |
| FOUNDATION-1 (stopgap, commit `a06a775`) | Agent 0 → handoff to Agent 2 | P0 | M0-BOOTSTRAP | DONE (review pending by Agent 2 under scene task) | `workspace.blood` (members core/math/ecs, toolchain `0.0.27`), `engine/core` (ErrorCode/ErrorContext/Error, `Handle<T>`), `engine/math` (Vec2/3/4, Mat3/4, Quat, Transform), `engine/ecs` (Entity, Entities registry, `SparseSet<T>`, TransformHierarchy). Verified: `blood check` clean, `blood lint` 0 findings, `blood test --engine vm` 19/19 passed. Covers core of BE-011..BE-017, BE-020..BE-028. |
| M0-PLATFORM (pre-work for BE-001..BE-005, BE-009) | Agent 1 | P0 | M0-BOOTSTRAP | DONE (`6408afe`) | `docs/setup.md` (verified commands, missing prerequisites, E:-only env, proposed pins, untested install steps); `docs/proposals/platform_graphics_boundary.md` (reviewed by Agent 3, approved in `docs/contracts/m0_spike_contract.md` §6). Native spike still blocked: Clang/MSVC/Windows SDK and SDL3 not installed. |
| BE-030/031/032/033-scene (first slice) | Agent 2 | P0 | FOUNDATION-1 | DONE (`304a076`) | `engine/scene` (v1 JSON scene format, validated parse with `core.Error` context, deterministic serialization, ECS instantiation, atomic load), `schemas/scene.schema.json`, `docs/scene_format.md`; 10/10 VM tests; approved `core.ErrorCode` additions (+11 variants). |
| BE-100/109-prework — CLI skeleton | Agent 1 | P0 | M0-PLATFORM | DONE (`304a076`) | `tools/cli` (`version`/`help`, `--format text\|json`, JSON envelope valid on success/failure, exit codes 0/2, planned commands fail closed), `docs/cli_contract.md`; 10/10 VM tests. |
| BE-085/086/089/090/091-slice — physics queries | Agent 4 | P0 | math | DONE (`304a076`) | `engine/physics/2d` (Aabb2/Circle2 overlaps, raycasts, nearest-hit), `engine/physics/3d` (Aabb3/Sphere3/AABB-sphere overlaps, raycasts, nearest-hit), `docs/physics.md`; 21/21 VM tests. |
| BE-050/018/056-slice — render_api + NullRenderer | Agent 3 | P0 | core, math | DONE (`304a076`) | `engine/renderer/api` (typed handles, descriptors, PresentMode, NullRenderer frame/resource lifecycle, recorded-frame accessors, index+generation resource tables, diagnostics counters), `docs/renderer.md`; 11/11 VM tests. Deviations accepted in contract §8. |
| M0-GRAPHICS (pre-work for BE-006..BE-008, BE-050) | Agent 3 | P0 | M0-BOOTSTRAP | DONE (`6dc2842`) | `docs/proposals/renderer_contract.md` (10 sections, environment scan, FFI probe 4/4 VM tests, platform boundary review); approved with decisions in `docs/contracts/m0_spike_contract.md` §6. SDL_GPU spike still blocked on SDL3 + native toolchain. |
| M0-QA (pre-work for BE-019, BE-103, BE-135) | Agent 4 | P0 | M0-BOOTSTRAP | DONE | `docs/proposals/test_strategy.md` (VM workflow evidence, test layout/policy, runtime update order, BE-019a harness definition); approved with decisions in `docs/contracts/m0_spike_contract.md` §7. |

### Round 2 assignments (DONE, `e486afb`)

| Task | Owner | Priority | Dependencies | Status | Deliverable |
|---|---|---|---|---|---|
| BE-011/012/013 — lifecycle contract, clock/time APIs, fixed-step scheduler | Agent 2 | P0 | FOUNDATION-1 | DONE (`e486afb`) | `engine/core/{time,fixed_step,lifecycle}.blood` + 20 VM tests, `docs/core_runtime.md`. |
| BE-092 — 2D spatial-grid broadphase | Agent 4 | P1 | physics2d slice | DONE (`e486afb`) | `engine/physics/2d/broadphase.blood` + 8 VM tests, `docs/physics.md` updated. |
| BE-105/106-slice — CLI `validate` and `inspect` over scene JSON | Agent 1 | P0 | CLI skeleton, scene v1 | DONE (`e486afb`) | `tools/cli` `validate [--strict]` + `inspect` (text/JSON), 17 CLI tests, `docs/cli_contract.md` updated. |
| BE-060/070 — 2D orthographic and 3D perspective camera math | Agent 3 | P0 | render_api slice, math | DONE (`e486afb`) | `engine/renderer/2d` + `engine/renderer/3d` cameras + 11 VM tests, `docs/renderer.md` updated. |

### Round 3 assignments (DONE, `8fb38b0`)

| Task | Owner | Priority | Dependencies | Status | Deliverable |
|---|---|---|---|---|---|
| BE-019a — Headless runtime mode + deterministic harness skeleton | Agent 4 | P0 | core lifecycle/time/fixed-step, render_api NullRenderer | DONE (`8fb38b0`) | `engine/runtime` (`Runtime<H>`, `RuntimeHooks`, `RuntimeConfig`, `step_fixed`/`advance`, lifecycle unwind, stats/recorded-frame accessors), 9 VM tests, `docs/runtime.md`. |
| BE-015/016 — Logging categories/sinks + engine configuration | Agent 2 | P1 | core error model | DONE (`8fb38b0`) | `engine/core/{log,config}.blood` + 12 VM tests, `docs/core_runtime.md` updated. |
| Platform pure type slice (BE-004/005 pre-work) | Agent 1 | P0 | platform boundary proposal | DONE (`8fb38b0`) | `engine/platform` window/handle/metrics/event/error/internal types + 8 VM tests, `docs/platform.md`. |
| Renderer uploads/commands slice (BE-052..055 partial) | Agent 3 | P0 | render_api slice | DONE (`8fb38b0`) | `engine/renderer/api` payload metadata, `write_buffer`/`write_texture`, `push_uniform_data`, `bind_texture`, `IndexType`, extended stats/accessors + 4 new tests, `docs/renderer.md` updated. |

### Round 4 assignments (DONE, `ec8e502`)

| Task | Owner | Priority | Dependencies | Status | Deliverable |
|---|---|---|---|---|---|
| BE-036/037 — Asset manifest v1 + stable asset ID registry | Agent 2 | P0 | core, schemas | DONE (`ec8e502`) | `engine/assets` manifest parse/serialize/validate + `AssetRegistry`, 12 VM tests, `schemas/asset_manifest.schema.json`, `docs/asset_pipeline.md`. |
| BE-080..084-slice — Input state + named action mapping | Agent 4 | P0 | platform event types, core | DONE (`ec8e502`) | `engine/input` keyboard/mouse/gamepad state, `ActionMap`, pressed/held/released edge semantics, focus/disconnect handling, 9 VM tests, `docs/input.md`. |
| BE-061-slice — 2D sprite render path over render_api/NullRenderer | Agent 3 | P0 | render_2d camera, render_api slice | DONE (`ec8e502`) | `engine/renderer/2d/sprite.blood` (`Sprite2D`, `SpriteRenderer2D`, sorting, quad buffers, uniforms, textures, frame submit) + 4 VM tests, `docs/renderer.md` updated. |
| Platform service abstraction + deterministic test backend | Agent 1 | P1 | platform pure types, boundary proposal | DONE (`ec8e502`) | `engine/platform/service.blood` + `test_backend.blood` (`PlatformBackend`, `Platform<B>`, `TestPlatformBackend`) + 10 new tests (18 platform total), `docs/platform.md` updated. |

### Round 5 assignments (M1-track, pure logic; dispatched after `ec8e502`)

| Task | Owner | Priority | Dependencies | Status | Deliverable |
|---|---|---|---|---|---|
| BE-030/041 — Project manifest v1 + scene/asset cross-validation | Agent 2 | P0 | core, scene, assets | ASSIGNED | New `engine/project` package (member scaffolded): project.json v1 parse/serialize/validate (version/name/entry_scene/asset_manifest paths, lenient/strict unknown fields, deterministic output), `schemas/project.schema.json`, `docs/project_format.md`; cross-validation `validate_scene_assets` against `AssetRegistry` (missing asset → `ASSET_NOT_FOUND`, non-image for Sprite → new approved `ASSET_TYPE_MISMATCH`, structured file/entity/component/asset context, collect errors deterministically); add `AssetTypeMismatch` to `core.ErrorCode` + test; VM tests; `docs/asset_pipeline.md` update. |
| BE-029 — Explicit system schedule / phase registry | Agent 4 | P0 | core lifecycle/fixed-step, runtime | ASSIGNED | `engine/runtime`: explicit phase registry per contract §7.3 (`Fixed.PrePhysics` → `Fixed.PostPhysics` → `Frame.Update` → `Frame.RenderPrepare`), stable unique system IDs, explicit order + registration-order tie-break, duplicate-ID rejection, explicit unregister, register-after-init rejection, deterministic execution ordering usable with static dispatch (no dyn/stored capturing closures), tests with recording systems; wire into `Runtime` hooks/advance where clean (documented); `docs/runtime.md` update. |
| BE-105/106/111-slice — CLI asset manifest validation + inspection | Agent 1 | P0 | CLI, assets package | ASSIGNED | `tools/cli`: `validate --assets [--strict]` and `inspect --assets` over injected asset manifest JSON text (using `engine/assets`), warnings/errors with structured context, deterministic text + JSON output, `--file NAME` optional label (default `<stdin>`) propagated to context.file; update `docs/cli_contract.md` + tests. |
| BE-071-slice — 3D mesh draw path over render_api/NullRenderer | Agent 3 | P0 | render_3d camera, render_api slice | ASSIGNED | `engine/renderer/3d`: mesh data (positions/normals/uvs + U16/U32 indices), `MeshRenderer3D` create/destroy/draw_frame over `render_api`/NullRenderer: vertex/index buffers via `write_buffer`, pipeline (depth test/write enabled, cull back, [0,1] depth), Camera3D view-projection uniform + per-mesh model uniform, recorded-frame/uniform-bytes/depth-flag/leak/error/skip tests; package dep on render_api; `docs/renderer.md` update. |

**Authorization note:** Because the host lacks Clang/MSVC/Windows SDK and SDL3, Agent 0 authorizes pure-logic engine foundation work that has no native/GPU dependency (tested via `blood check`, `blood lint`, `blood test --engine vm`). Native platform, SDL_GPU spike, and anything requiring compiled binaries remain blocked until the human approves an E:-only toolchain/SDL3 install plan. M0 stays IN PROGRESS; no milestone gate is claimed.

### M0 backlog status (Epic 00)

| ID | Task | Owner | Priority | Deps | Status | Notes |
|---|---|---|---|---|---|---|
| BE-001 | Initialize repository and Blood workspace | Agent 1 | P0 | — | BLOCKED (native build) | Repo git-initialized; Blood workspace scaffold pending toolchain prerequisites. |
| BE-002 | Pin compiler and dependency versions | Agent 1 | P0 | BE-001 | IN PROGRESS | Blood 0.0.27 pinned in docs; SDL3/LLVM/MSVC versions pending availability. |
| BE-003 | Establish FFI and native linking conventions | Agent 1 | P0 | BE-002 | BLOCKED | Needs working native link (Clang + MSVC/SDK). |
| BE-004 | Integrate SDL3 initialization | Agent 1 | P0 | BE-003 | NOT STARTED | Requires SDL3 SDK + boundary contract approval. |
| BE-005 | Create native window and event loop | Agent 1 | P0 | BE-004 | NOT STARTED | |
| BE-006 | Initialize SDL_GPU and present a frame | Agent 3 | P0 | BE-005 | NOT STARTED | Requires approved platform↔graphics boundary. |
| BE-007 | Prove shader and textured 2D rendering | Agent 3 | P0 | BE-006 | NOT STARTED | |
| BE-008 | Prove depth-tested 3D rendering | Agent 3 | P0 | BE-006 | NOT STARTED | |
| BE-009 | Add initial CI build/smoke-test pipeline | Agent 1 | P0 | BE-001, BE-005 | NOT STARTED | Blocked on verified native build commands. |
| BE-010 | Record feasibility report and target limitations | Agent 0 | P0 | BE-007, BE-008, BE-009 | NOT STARTED | M0 exit gate. |

Status vocabulary: NOT STARTED / ASSIGNED / IN PROGRESS / BLOCKED / READY FOR REVIEW / DONE. A task is DONE only when acceptance criteria pass with observed evidence and Agent 0 has reviewed the diff.

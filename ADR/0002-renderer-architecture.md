# ADR 0002 — Shared renderer architecture (backend-independent API + SDL_GPU backend)

- **Status:** Accepted (architecture); SDL_GPU feasibility gate open (BE-006..BE-008)
- **Date:** 2026-12-30
- **Deciders:** Agent 0 (orchestrator)
- **Consulted:** Agent 3 (graphics), Agent 1 (platform), Agent 2 (core), Agent 4 (runtime/QA)

## Context

`IMPLEMENTATION_PLAN.md` §2 and §4.4 require one renderer that serves both 2D and 3D through shared device/resource/frame infrastructure. It must be testable without a GPU (NullRenderer), must not expose SDL_GPU types to game code, and must validate device lifecycle and shader workflow before broad implementation.

## Decision

1. **One renderer API, two paths.** `engine/renderer/api/` defines a backend-independent API with typed handles (ADR 0003) covering device/frame lifecycle, buffers, textures/samplers, shaders/pipelines and command submission. `engine/renderer/2d/` and `engine/renderer/3d/` are consumers of that API, not separate engines.
2. **SDL_GPU is the only real backend for Alpha** (`engine/renderer/sdl_gpu/`). All SDL_GPU bindings and types stay inside the backend/sdl_gpu package; SDL_GPU headers/FFI are reached through the platform/GPU boundary approved in the M0 contract.
3. **Frame lifecycle is explicit and simple:** begin frame → encode passes/commands → submit → present. No render-graph abstraction, no multiple backends, no PBR/node materials/compute features for Alpha.
4. **Resource lifetime:** explicit typed handles, deterministic create/destroy, stale/double-destroy detection in debug/test builds (BE-056), and failure cleanup on both success and error paths. Public API never exposes raw GPU pointers.
5. **NullRenderer** implements the renderer API for headless tests and non-rendering workflows (BE-018); ownership of its implementation is coordinated by Agent 0 (Agent 3 proposes, Agent 4 consumes).
6. **Coordinate and clip-space conversion stays in the backend.** Engine-facing math follows ADR 0004 (right-handed, +Y up, radians, column-major matrices, engine clip depth [0,1]); backend-specific clip-space rules (e.g. SDL_GPU/Vulkan-style conventions) are documented inside the backend.
7. **Shaders:** shader source, build/loading rules and per-target compile workflow are owned by Agent 3 and must be demonstrated during BE-007/BE-008 before the renderer API is frozen.
8. **Boundary with platform (Agent 1):** window creation/lifetime and event loop belong to platform; GPU device lifecycle, swapchain association, resource creation and presentation belong to the renderer; shutdown order and failure unwinding are fixed in `docs/contracts/m0_spike_contract.md`. Exact signatures require joint review (Agent 1 proposal + Agent 3 review + Agent 0 approval).

## Consequences

- Broad renderer work (BE-050+) waits for the M0 gate (BE-010) and an approved renderer API proposal.
- 2D and 3D share device, resource and frame infrastructure; duplicated resource management is a review rejection.
- Headless tests never initialize a GPU device.

## Open items

- BE-006..BE-008 feasibility proof and shader workflow documentation (blocked: SDL3, shader tools, clang/MSVC/Windows SDK not installed).
- Platform↔graphics boundary and renderer API contract proposals are approved by Agent 0 (see `docs/contracts/m0_spike_contract.md` §6; `docs/proposals/platform_graphics_boundary.md`, `docs/proposals/renderer_contract.md`). Implementation against them stays gated on the M0 spike prerequisites.

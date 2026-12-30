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

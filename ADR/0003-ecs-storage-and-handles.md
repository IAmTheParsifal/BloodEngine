# ADR 0003 — Sparse-set ECS, entity identity, typed handles, and error conventions

- **Status:** Accepted
- **Date:** 2026-12-30
- **Deciders:** Agent 0 (orchestrator)
- **Consulted:** Agent 2 (core), Agent 4 (runtime/QA), Agent 3 (graphics)

## Context

`IMPLEMENTATION_PLAN.md` §2, §4.1 and §4.5 require a predictable foundation: sparse-set ECS, stale-safe entity handles, explicit errors with stable codes, explicit resource ownership, and no hidden global state. These conventions apply across modules.

## Decision

1. **ECS storage:** sparse-set component storage. Entity identity is an index plus generation. Destroyed entity handles must never resolve after slot reuse. Queries return deterministic results in a documented iteration order. Components are plain data; no GPU handles, I/O or platform calls inside components. ECS does not depend on renderer, audio, physics implementation or editor.
2. **Typed handles (resources, entities, future GPU/audio/asset handles):** handle = opaque value carrying index + generation (or the approved equivalent verified against Blood 0.0.27). Resolution validates the generation; stale or invalid handles return an explicit invalid-handle error in runtime paths and are detectable in tests. Ownership and destruction semantics are documented per handle type. No raw pointers or backend-native types in public APIs.
3. **Errors/results:** failures are explicit values (Blood `fails`/error types) carrying a stable machine-readable `code` (UPPER_SNAKE, e.g. `ASSET_NOT_FOUND`), a human message, and optional structured context (file, field, entity, component, asset). Error paths are tested. Functions never return success after a failed operation; placeholder commands that always succeed are forbidden.
4. **No hidden global state.** Subsystems receive dependencies explicitly. Where a singleton is unavoidable it is documented with lifecycle and test implications. Tests substitute time/filesystem/platform services via `provide`.
5. **Module boundaries:** `core` has no engine-module dependencies; `math` depends on `core` at most; `ecs` depends only on `core`; `physics2d/3d` depend on `math` + `core` with ECS adapters in `runtime`; `scene` depends on `ecs + math`; `assets` owns identity/metadata/CPU data and reaches GPU upload only through approved resource interfaces.
6. **CLI diagnostics envelope:** JSON output shape is fixed by the M0 contract (`success`, `command`, structured `errors[]`, `warnings[]`, plus result data). The same error code vocabulary is shared by core, runtime and CLI.

## Consequences

- Tests must cover handles/generations, sparse-set invariants, error paths and deterministic iteration (BE-024..BE-027, BE-131).
- Any change to handle representation, error contract or ECS storage requires an ADR amendment + Agent 0 approval.
- Agent 2's M0 contract proposal must cast these decisions into Blood 0.0.27-verified signatures before implementation begins.

## Open items

- Concrete error type shape and handle generic design (Agent 2 proposal, M0).
- Error code registry location and format (proposed: documented in `docs/` and mirrored by constants in `engine/core`).

# ADR 0004 — Coordinate conventions and versioned data formats

- **Status:** Accepted (provisional until Agent 2/3 review in M0)
- **Date:** 2026-12-30
- **Deciders:** Agent 0 (orchestrator)
- **Consulted:** Agent 2 (core/math), Agent 3 (graphics), Agent 4 (runtime/QA)

## Context

`IMPLEMENTATION_PLAN.md` §2.3 and §10.2 require one documented coordinate/unit convention and versioned, schema-backed project data before gameplay APIs are built. Backend-specific clip-space rules must not leak into gameplay code.

## Decision

### World and math conventions

1. **3D world:** right-handed, **+Y up**, **+X right**, camera looks along **-Z**. 1 world unit = 1 meter.
2. **2D world:** exists in the XY plane of the same right-handed space: **+X right, +Y up**; 2D camera defaults to an orthographic view looking along **-Z**. Sprites live in the XY plane.
3. **Screen/UI space:** origin at **top-left**, +X right, +Y down. Conversion to/from world space happens in the 2D camera/viewport path, never in gameplay data.
4. **Angles:** radians internally everywhere. Degrees are accepted only at documented API edges and converted immediately.
5. **Vectors:** column vectors. **Matrices:** column-major storage; composition applies as `v' = M * v`; transforms compose as `world = parent_world * local`. `Mat3`/`Mat4` follow the same storage rule.
6. **Rotations:** quaternions stored `(x, y, z, w)` with `w` scalar; rotation operations normalize and document degenerate-input behavior.
7. **Clip space (engine contract):** right-handed view space mapped to clip-space NDC with depth range **[0, 1]** (SDL_GPU/Vulkan/D3D style). Any backend-specific flip, divisor or depth-range conversion is implemented inside the renderer backend and documented there. 2D ortho camera follows the same engine-facing convention (2D screen mapping handled by the 2D camera/viewport).
8. **Simulation default:** 60 Hz fixed timestep with bounded catch-up; rendering is variable-rate and separate.
9. **Numerical tolerances:** defined per test/type in the math tests (proposed: `f32` epsilon `1e-5` relative, documented in `engine/math`).

### Project, scene, prefab, asset, material formats

10. **Versioned JSON:** every persisted format has an integer `version` field, a schema under `schemas/` (`project.schema.json`, `scene.schema.json`, `prefab.schema.json`, `asset_manifest.schema.json`, `material.schema.json`), and valid/invalid fixtures.
11. **Unknown fields:** ignored on read with a warning by default (forward compatibility); strict validation mode rejects them with a field-level error. Missing required fields, duplicate stable IDs, unsupported versions, unknown component types and malformed values are structured errors naming file + field (or entity/component).
12. **Atomic loads:** validate before mutating live state; a failed scene/format load leaves the existing scene untouched.
13. **Stable identity:** scenes/prefabs reference assets by **stable logical asset IDs**, never by source path. Source-path changes never change logical IDs. Runtime-only data (pointers, GPU handles, memory addresses, ECS slot layout) is never serialized.
14. **Determinism:** serialization emits deterministic ordering of entities/fields where output stability matters; round-trip tests are required (BE-032..BE-034, BE-132).
15. **Migration:** format version changes need a migration hook or documented rejection and tests.

## Consequences

- Math API and scene schema must encode these conventions directly; any deviation needs an ADR amendment.
- Renderer backend owns clip-space conversion; gameplay code and scene data never contain backend-specific flips.
- Agent 2's core/scene proposal and Agent 3's renderer proposal must confirm feasibility against Blood 0.0.27; Agent 0 updates the ADR status after that review.

## Open items

- Confirm exact 2D screen mapping and projection matrix forms in BE-020..BE-023 and BE-060/BE-070.
- Finalize scene component serialization shape in BE-031.

# ADR 0001 — Native platform layer, Blood toolchain pin, and SDL3

- **Status:** Accepted (toolchain/dependency verification still open under BE-001..BE-003)
- **Date:** 2026-12-30
- **Deciders:** Agent 0 (orchestrator)
- **Consulted:** Agent 1 (platform), Agent 3 (graphics)

## Context

BloodEngine is written primarily in Blood and targets native desktop first. `IMPLEMENTATION_PLAN.md` §2 selects SDL3 as the platform layer and SDL_GPU as the proposed initial GPU interface, with Blood treated as a compatibility risk that must be pinned and verified.

Bootstrap inspection of the build machine on 2026-12-30:

- Blood `0.0.27 (#7bcb4607, store vintage #b6a0044a)` is installed and on PATH.
- `blood new`, `blood check`, `blood test --engine vm` and `blood lint` work.
- Native compile/link (`blood build`, native `blood test`) fails: no `clang.exe` and no MSVC Build Tools / Windows SDK are installed.
- SDL3 is not installed or vendored anywhere on the build machine.

## Decision

1. **Pin Blood `0.0.27`** in `workspace.blood` (`toolchain: "0.0.27"`) when the workspace is created (BE-001). Upgrades require a dedicated change with a full test run and compatibility report; never upgrade in a feature branch.
2. **Native desktop first, Windows x86-64 as the primary development target** until other targets are actually exercised. Platform parity is never assumed; each supported target must be listed with its tested OS/compiler/GPU combination.
3. **SDL3 is the platform layer** for windowing, events, input integration, timing/filesystem services and platform initialization. SDL3 is an implementation dependency, not part of the gameplay API.
4. **FFI isolation:** all `extern service` declarations, C ABI structs, native handles and any C shim live in `engine/platform/`. No SDL types, raw handles or pointers leak into gameplay-facing modules. Direct Blood FFI is preferred; a small C shim is added only when direct FFI is proven brittle or unsafe (BE-003 must verify ABI layout, callbacks, allocator and ownership with a working test).
5. **SDL_GPU stays the proposed initial GPU interface**, subject to the M0 feasibility gate (BE-006..BE-008). If shader or backend constraints block it, Agents 1 and 3 present alternatives to Agent 0 before broad renderer work starts.
6. **Toolchain dependency pinning (BE-002)** records exact versions and provenance (hashes/URLs) of: Blood, Clang/LLVM, MSVC Build Tools / Windows SDK, SDL3 (proposed: latest stable 3.x, exact version to be recorded at install time). No third-party binaries are committed untracked; downloaded native archives go through `Ffi.archives` with SHA-256 or documented system prerequisites.
7. **CLI** lives in `tools/cli/` as a separate consumer of public runtime/project APIs, never embedding engine internals.

## Consequences

- Native windowing, FFI and SDL_GPU code cannot be implemented or validated until Clang 16+ (or compatible MSVC toolchain as Blood requires), the Windows SDK, and SDL3 development files are installed. `docs/setup.md` (Agent 1) records verified vs blocked commands and exact install steps.
- Pure-logic Blood code can still be developed and tested via `blood check`, `blood lint` and `blood test --engine vm` in the meantime.
- Platform-facing interfaces use engine-owned wrapper types (window, event) and explicit lifecycle; SDL3 version-specific behavior is verified, not assumed.

## Open items

- Install Clang/LLVM + MSVC Build Tools (VCTools workload) + Windows SDK, and SDL3 3.x development SDK (human go-ahead needed for system-wide installs).
- BE-002: record exact pinned versions and provenance.
- BE-003: working FFI call compile/link/run + documented conventions.
- BE-006..BE-008: SDL_GPU feasibility evidence.
- Platform↔graphics boundary approved by Agent 0 after Agent 3 review (`docs/contracts/m0_spike_contract.md` §6; `docs/proposals/platform_graphics_boundary.md`); implementation still blocked on the prerequisites above.

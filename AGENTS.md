# BloodEngine — Agent Instructions

BloodEngine is a small, robust, native-first 2D/3D game engine written primarily in Blood, designed for AI-agent-assisted game development. The runtime, public APIs, structured project files, CLI, diagnostics, documentation and automated verification are the product. The visual editor is intentionally minimal.

## Read first (every agent, every session)

1. `IMPLEMENTATION_PLAN.md` — execution source of truth: scope, architecture, backlog, milestones, Definition of Done.
2. `AGENT_ROLES_AND_PROMPTS.md` — Shared Instructions (Section 1), your role prompt, task template (Section 8), required completion report (Section 9), collaboration protocols (Section 10).
3. `ADR/` — accepted architecture decisions.
4. `docs/contracts/m0_spike_contract.md` — current milestone contracts and assignments.
5. Your task in the task board: `IMPLEMENTATION_PLAN.md` Section 17.

## Verified environment (bootstrap, 2026-12-30)

- **Blood compiler (pinned):** `blood 0.0.27 (#7bcb4607, store vintage #b6a0044a)`, installed via the official Windows installer, `blood` on PATH. Pin `toolchain: "0.0.27"` in `workspace.blood` when the workspace is created (BE-001). Do not upgrade.
- **Works right now:** `blood new`, `blood check`, `blood test --engine vm`, `blood lint`, `blood guide`, `blood map`, `blood show`.
- **Blocked right now:** native compile/link (`blood test`, `blood build`, `blood run`) — no `clang.exe` and no MSVC Build Tools / Windows SDK are installed on the build machine. Details and install steps: `docs/setup.md`.
- **SDL3:** not installed or vendored on the build machine yet; exact version is not pinned until BE-002. Do not assume parity with upstream docs.
- **Repository:** git repo, default branch `main`.

## Non-negotiables (summary of AGENT_ROLES_AND_PROMPTS.md Section 1)

1. `IMPLEMENTATION_PLAN.md` is the source of truth. Proposed changes go to Agent 0 as an architecture proposal; never silently contradict it.
2. Never invent Blood syntax, stdlib APIs, compiler flags, package directives or FFI behavior. Verify against `blood 0.0.27`: `blood guide`, `blood guide std`, `blood show`, `blood map`, or a minimal compile/test experiment.
3. Keep native FFI, SDL3 types and raw pointers inside `engine/platform/` (and the approved GPU boundary). No SDL/GPU types in gameplay-facing APIs.
4. Follow dependency direction (`IMPLEMENTATION_PLAN.md` §3.1). Lower layers never depend on higher layers.
5. Public APIs are small, consistent, documented, explicit about ownership/lifecycle, and testable headlessly where applicable.
6. Every tool/agent-facing error is actionable: stable error code, message, file/field context where available.
7. Tests: add/update them with behavior; never report a test as passing unless you ran it and observed success. Compiling is not proof of runtime behavior.
8. No unapproved dependencies, toolchain upgrades, public API/schema changes, new subsystems or scope expansion.
9. Never edit files owned by another agent (see Ownership below) without an orchestrator-assigned task.
10. Never overwrite or discard another agent's work; check `git status` and diffs before touching shared state.
11. No secrets, local machine paths, generated binaries, build caches or credentials in commits.
12. No placeholder stubs that silently succeed; no unbounded TODOs.

## Ownership

| Area | Owner |
|---|---|
| `IMPLEMENTATION_PLAN.md`, `AGENTS.md`, `README.md`, `ADR/`, `docs/contracts/` | Agent 0 (`blood-orchestrator`) |
| Blood workspace/build config, `package.blood`, `package.lock`, `engine/platform/`, `tools/cli/`, packaging, platform smoke tests, `docs/setup.md` | Agent 1 (`blood-platform`) |
| `engine/core/`, `engine/math/`, `engine/ecs/`, `engine/scene/`, `engine/assets/` (CPU data), `schemas/` | Agent 2 (`blood-core`) |
| `engine/renderer/` (api, common, 2d, 3d, sdl_gpu), shaders, renderer tests/docs | Agent 3 (`blood-graphics`) |
| `engine/input/`, `engine/audio/`, `engine/physics/`, `engine/runtime/`, `engine/editor/`, `examples/`, integration tests/fixtures, QA docs | Agent 4 (`blood-runtime-qa`) |

- `docs/proposals/` and `docs/reports/` are per-task scratch: only the assigned agent writes its own named file.
- Shared files (`IMPLEMENTATION_PLAN.md`, `AGENTS.md`, `README.md`, `ADR/`, `docs/contracts/`, workspace manifests) have exactly one editor at a time; Agent 0 assigns that editor in the task.

## Storage rule (project owner, mandatory)

- **Never store or save anything on `C:`** — the drive is nearly full. Temp files, caches, downloads, build outputs and experiments go on `E:` only (the checkout is on `E:`).
- Before running `blood` (or any tool that caches in temp) in a shell, point everything to `E:`:
  ```powershell
  $env:TEMP='E:\Temp'; $env:TMP='E:\Temp'
  $env:BLOOD_CACHE_DIR='E:\BloodEngine-cache\blood\cache'
  $env:BLOOD_PKG_CACHE='E:\BloodEngine-cache\pkgs'
  $env:BLOOD_DB='E:\BloodEngine-cache\db'
  ```
- Temp experiment packages live under `E:\Temp\...` and are deleted when done. If a tool ignores these variables and writes to `C:`, stop and report it.

## GitHub repository

- Remote: `origin` → `https://github.com/IAmTheParsifal/BloodEngine`, branch `main`.
- Agent 0 commits and pushes regularly after each integrated task/proposal batch. Specialists do not run git mutations unless a task explicitly assigns them.

## Working rules

- Branch per task: `agent/<platform|core|graphics|runtime>/BE-XXX-slug`; Agent 0 controls merges into `main`. Until Agent 0 says otherwise, agents only edit their working tree and leave committing to the orchestrator.
- Use the task template (AGENT_ROLES_AND_PROMPTS.md §8) for every assignment and return the Section 9 completion report after every task.
- If blocked: report what was attempted, exact error, blocker category (toolchain/architecture/API/environment/implementation), minimal repro, realistic alternatives, and the decision needed from Agent 0. Do not work around missing contracts by inventing incompatible APIs.
- API change protocol: stop before the incompatible change, write a short proposal, send it to Agent 0, continue only after approval.
- Formatting/checks per module: `blood check` and `blood lint` always; tests via the narrowest command that actually executes (`blood test --engine vm` while native is blocked; native `blood test <pattern>` once the toolchain is installed). No formatter is configured yet.

## Verified commands (bootstrap)

| Command | Status | Notes |
|---|---|---|
| `blood check` | Verified PASS | Typecheck + ownership, no Clang needed. |
| `blood lint` | Verified PASS | 0 findings on stock template. |
| `blood test --engine vm` | Verified PASS | Executes tests on the VM without native codegen. Use for pure-logic tests while native is blocked. |
| `blood test` | BLOCKED | Native codegen: `could not start clang.exe` (no Clang / MSVC / Windows SDK). |
| `blood build` | BLOCKED | Same as above. |
| `blood run` | BLOCKED | Same as above. |
| `blood new PATH [--name PKG] [--lib\|--workspace]` | Verified PASS | Stock template layout: `package.blood`, `main.blood`, `.gitignore`, `.gitattributes`, `AGENTS.md`. |

Install prerequisites for the blocked commands as described in `docs/setup.md` (Agent 1 owns that file; system-wide installs need the human's go-ahead).

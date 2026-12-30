# BloodEngine Setup & Toolchain Verification

- **Owner:** Agent 1 (`blood-platform`) — authoritative setup/verification document per `docs/contracts/m0_spike_contract.md` §1.
- **Last verified:** 2026-12-30 on the primary Windows x86-64 build machine, Blood `0.0.27`.
- **Legend:**
  - **VERIFIED** — the exact command was run in this environment and its observed outcome is recorded below.
  - **UNTESTED** — not run (system-wide installs, downloads or native builds need human go-ahead and missing prerequisites); must be re-verified and recorded here after installation.

## 1. Blocker summary

| Prerequisite | Required version | State | Evidence |
|---|---|---|---|
| Blood compiler | `0.0.27` (pinned in `workspace.blood`) | **INSTALLED / WORKING** | `blood --version` → `blood 0.0.27 (#7bcb4607, store vintage #b6a0044a)` (exit 0) |
| Clang / LLVM (native compiler driver) | Clang 16+ (per Blood's own error hint) | **MISSING** | `blood build` fails with `could not start clang.exe`; `clang.exe`/`clang-cl.exe` not on PATH, not in standard LLVM/Build Tools locations, not found by drive search; `BLOOD_CC` unset |
| MSVC Build Tools (VCTools workload) + Windows SDK | VS 2022 Build Tools VCTools workload + Windows SDK (per Blood's own error hint) | **MISSING** | `cl.exe`, `link.exe`, `lld-link.exe`, `rc.exe`, `vswhere.exe` not on PATH; Visual Studio / Windows Kits install directories and registry keys absent; `winget list` shows none installed |
| SDL3 development SDK (host Windows x64) | SDL3 3.x — exact version to pin in BE-002 (proposed) | **MISSING** | No host SDL3 headers/import library; unrelated PSP-target SDL3 3.4.14 headers/libs and an application-bundled `SDL3.dll` 3.4.2 exist but are neither usable nor approved (see §3) |
| CMake / Ninja (only if building SDL3 from source) | n/a — optional, not selected | **MISSING** | Not on PATH |
| Native compile/link/test/run, SDL3/SDL_GPU smoke tests | — | **BLOCKED / NOT RUN** | No native toolchain or SDL3 SDK; see §2 |

Pure-logic Blood work is not blocked: `blood check`, `blood lint`, and `blood test --engine vm` run without Clang.

## 2. Verified commands (executed 2026-12-30)

Environment for every run: E:-only storage variables from §6 set (`TEMP`, `TMP`, `BLOOD_CACHE_DIR`, `BLOOD_PKG_CACHE`, and a probe-specific `BLOOD_DB`). Probe package created fresh at `E:\Temp\agent1-m0probe\hello` via `blood new hello` and removed after verification.

| Command | Result | Observed output (excerpt) |
|---|---|---|
| `blood --version` | **PASS** (exit 0) | `blood 0.0.27 (#7bcb4607, store vintage #b6a0044a)` |
| `blood new hello` | **PASS** (exit 0) | `created Blood package 'hello' in hello`; files: `.gitattributes`, `.gitignore`, `AGENTS.md`, `main.blood`, `package.blood` |
| `blood check` | **PASS** (exit 0) | `ok: check` |
| `blood lint` | **PASS** (exit 0) | `ok: 0 lint findings` |
| `blood test --engine vm` | **PASS** (exit 0) | `ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0` |
| `blood test` (native engine) | **BLOCKED** (exit 2) | `refused hello.greets: [lower] rejected emit: could not start clang.exe; hint: check that the compiler exists and is executable. Blood requires Clang 16+ and Windows SDK / MSVC libraries...` and `executed=0 passed=0 failed=0 skipped=0 refused=1` |
| `blood build` | **BLOCKED** (exit 1) | `error: [lower] rejected emit: could not start clang.exe; hint: check that the compiler exists and is executable. Blood requires Clang 16+ and Windows SDK / MSVC libraries...` |
| `blood run` | **BLOCKED** (exit 1) | Same `could not start clang.exe` error as `blood build` |
| `blood toolchain list` | **PASS** (exit 0) | `no toolchains installed` (the active 0.0.27 compiler is installed standalone, not via `blood toolchain install`) |
| `blood check` on a draft-types probe (`extern service` + `ffi: Ffi { symbols: [...] }`) | **PASS** (exit 0) | `ok: check` — typechecks FFI declarations without Clang; linking/calling FFI is **UNTESTED** until the native toolchain exists |
| `blood build` on the draft-types probe | **BLOCKED** (exit 1) | Same `could not start clang.exe` error |

Help-text facts observed (`blood build -h`, `blood test -h`, `blood guide packages`, `blood guide ffi`): `blood build` supports `--dev`/`--release`/`--opt`/`--lto`/`--emit exe|dylib|cdylib|staticlib|ir`/`--target`; `blood test` supports `--engine vm|native`; native emission uses `clang.exe` and is not replaced by a Blood flag.

Not run / blocked in this task: native `blood test`, `blood build`, `blood run` (any package), SDL3 FFI compile/link/run, SDL_GPU tests, manual window/GPU smoke tests.

## 3. Missing-prerequisite evidence

Read-only inspection performed 2026-12-30:

- **PATH lookup:** `Get-Command` and `where.exe` find `blood` and `winget`; `clang.exe`, `clang-cl.exe`, `cl.exe`, `link.exe`, `lld-link.exe`, `rc.exe`, `vswhere.exe`, `cmake.exe`, `ninja.exe`, `scoop`, `choco` are missing.
- **Environment variables:** `BLOOD_CC`, `BLOOD_TOOLCHAIN`, `BLOOD_STD_STORE`, `BLOOD_WASM_LD`, `VCINSTALLDIR`, `VCToolsInstallDir`, `WindowsSdkDir`, `INCLUDE`, `LIB`, `LIBPATH`, `SDL3_DIR`, `SDL_DIR`, and any `SDL*` variable are unset. `BLOOD_*` storage variables are set per shell only (§6).
- **Standard install locations and registry (all absent):** LLVM directories under Program Files; Visual Studio / Build Tools directories and the VS7 registry key; Windows Kits 10/8.1 directories and the `Windows Kits\Installed Roots` registry key; `vswhere.exe`; common SDK/vcpkg/package-manager directories on the system and user profile.
- **Drive searches:** no `clang*.exe`, `cl.exe`, `lld-link.exe`, or `rc.exe` found under the project drive, user profile, Program Files, temp, or ProgramData roots.
- **SDL3:** no host `SDL3/SDL.h` or `SDL3.lib` found in standard locations. Two unrelated traces were found and rejected:
  - an unrelated PSP-target toolchain on the project drive ships SDL3 **3.4.14** headers and libraries for the PSP target (not a host Windows x64 development SDK);
  - an installed desktop application bundles a runtime `SDL3.dll` **3.4.2** (runtime binary only, no headers/import library, not an approved dependency).
  - Neither is approved for BloodEngine; do not reference or copy them. SDL3 must come from the pinned official source recorded in BE-002.
- **Catalog snapshots (read-only `winget` queries; not installed):** `winget show LLVM.LLVM` → version `23.1.7`; `winget show Microsoft.VisualStudio.2022.BuildTools` → version `17.14.47`; `winget search SDL` → community entry `RobedPixel.SDL3` `3.4.14` (not an official SDL project source; do not treat it as the approved provenance). Catalog versions change over time; BE-002 records the exact installed versions.
- **`winget list` filter:** no LLVM/Clang, Visual Studio Build Tools, or Windows SDK installed.

Blocker category: **environment / toolchain**. Minimal reproduction: fresh temp package → `blood build` → `error: [lower] rejected emit: could not start clang.exe`. No agent-side workaround produces native binaries without Clang + MSVC/Windows SDK libraries.

## 4. Prerequisites and proposed dependency pins (BE-002)

Exact versions and provenance (URLs, archive SHA-256) are recorded by BE-002 when installed. Proposed pin rules for Agent 0 approval:

| Dependency | Role | Proposed pin / version rule | Provenance requirement | Verified how |
|---|---|---|---|---|
| **Blood** | Primary compiler/toolchain | **Pinned `0.0.27`** in `workspace.blood` (`toolchain: "0.0.27"`). Never upgrade in a feature branch. | Official Blood installer / release for `0.0.27`. | `blood --version` must report `blood 0.0.27 (#7bcb4607, store vintage #b6a0044a)` (VERIFIED). |
| **LLVM / Clang** | Native compiler driver invoked by Blood (`clang.exe`) | Clang **16+** per Blood's error hint. Exact LLVM release selected and recorded in BE-002 (catalog candidate observed: `23.1.7`; not yet approved). One pinned version per supported target. | Official LLVM release installer or archive; record version and, for archives, SHA-256. Reachable via `PATH` or `BLOOD_CC`. | `clang.exe --version` ≥ 16; `blood build` exits 0 (**UNTESTED**). |
| **MSVC Build Tools + Windows SDK** | C runtime / import libraries / linker / resource compiler used with Clang on Windows | Visual Studio 2022 Build Tools with VCTools workload (`Microsoft.VisualStudio.Workload.VCTools`, `--includeRecommended`) + Windows SDK (catalog candidate observed: Build Tools `17.14.47`; SDK version recorded from installed state in BE-002). | Microsoft installer; record exact Build Tools and Windows SDK versions in BE-002. | `vswhere`/Windows Kits present; `blood build` and `blood run` succeed on a native package (**UNTESTED**). |
| **SDL3 development SDK** | Platform layer (windowing, events, input, platform init) and SDL_GPU | **3.x**, exact version pinned in BE-002 (not pinned yet; unrelated artifacts observed at 3.4.14 and 3.4.2 are not a basis for the pin). Pin an exact release and keep it fixed until a dedicated upgrade task. | Official SDL project release: Windows x64 development package or source build; record exact version, archive URL and SHA-256. Integrate as a documented system prerequisite or via `Ffi.archives` (`Archive { target, url, sha256 }`); never commit untracked binaries. | Headers + import library version macros match pin; BE-003 FFI link/run probe; BE-004 SDL init/shutdown; BE-005 window/events; BE-006..BE-008 SDL_GPU (**UNTESTED**, blocked). |
| **Shader compilation tooling** | SPIR-V/DXBC/MSL shader build/load for SDL_GPU | Owned by Agent 3; exact tool and version pinned in BE-007/BE-002. | Record tool name, version, provenance and hash. | Shader build + draw tests in BE-007/BE-008 (**UNTESTED**). |
| CMake / Ninja | Optional build tooling if SDL3 is built from source | Not required for prebuilt SDL3; not installed. | n/a | n/a |

Rules: no dependency, compiler version or native archive is added without Agent 0 approval and a recorded exact version/hash (M0 contract §1, ADR 0001). No toolchain upgrades as part of feature work.

## 5. Install and verification steps — **UNTESTED** (human go-ahead required)

Agents must not perform system-wide installs. These steps are **UNTESTED**; run them only after the human approves, then record observed versions/outputs here and in BE-002.

### 5.1 LLVM / Clang (UNTESTED)

1. Install LLVM from the official LLVM release for the pinned version (the `winget` package `LLVM.LLVM` is the package named by Blood's own hint; catalog version observed 2026-12-30: `23.1.7`).
2. Ensure `clang.exe` is on `PATH` or set `BLOOD_CC` to the full path of the installed `clang.exe` (Blood's error hint names `BLOOD_CC` as the override).
3. Verify: `clang.exe --version` reports Clang 16 or newer; open a new shell and run `blood build` in a throwaway E: temp package; expect exit 0.

### 5.2 Visual Studio Build Tools 2022 + Windows SDK (UNTESTED)

1. Install Build Tools with the C++ desktop workload and Windows SDK. Blood's error hint prints the exact command:

   ```text
   winget install Microsoft.VisualStudio.2022.BuildTools --override "--quiet --wait --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
   ```

2. Re-open the shell so updated environment variables are visible. Clang locates the MSVC/Windows SDK libraries; a separate developer prompt may not be required, but verify with an actual native build.
3. Verify: `vswhere` lists the Build Tools installation and a Windows Kits directory exists; `blood build` compiles and links a minimal package; `blood run` executes it.

### 5.3 SDL3 3.x development SDK (UNTESTED)

1. Select the exact SDL3 release in BE-002 and obtain the official Windows x64 development package (or build from official source).
2. Place or wire it as the approved prerequisite: documented system prerequisite path or `Ffi.archives` with URL + SHA-256 in `package.blood`/`workspace.blood` (BE-002/BE-003; `Ffi.archives` accepts `https://` `.tar.gz`/`.zip` with a 64-hex SHA-256).
3. Verify: `SDL3/SDL.h` present, version macros (`SDL_MAJOR_VERSION` = 3, minor/micro match the pin), `SDL3.lib` import library and matching runtime `SDL3.dll` available; BE-003 FFI link/run probe passes; BE-004/005 window and event layer passes.
4. Do not use the unrelated PSP-target headers/libraries or the application-bundled `SDL3.dll` found on the build machine.

### 5.4 Post-install re-verification (UNTESTED)

After installation, re-run and record: `blood --version`; `blood build` / `blood run` / native `blood test` in a temp package; FFI smoke test (BE-003); SDL3 init/window/events (BE-004, BE-005); SDL_GPU feasibility (BE-006..BE-008). Replace the corresponding **BLOCKED/UNTESTED** rows in §2–§4 with observed results.

## 6. Environment variables

### 6.1 E:-only storage (mandatory project rule — VERIFIED in use)

Never store temp files, caches, downloads, build outputs or experiments on `C:`. Before any `blood` command:

```powershell
$env:TEMP='E:\Temp'; $env:TMP='E:\Temp'
$env:BLOOD_CACHE_DIR='E:\BloodEngine-cache\blood\cache'
$env:BLOOD_PKG_CACHE='E:\BloodEngine-cache\pkgs'
$env:BLOOD_DB='E:\BloodEngine-cache\db'
```

- Run repository commands from the checkout on `E:` (`E:\Project\BloodEngine`).
- Temp packages live under `E:\Temp\...` and are deleted when done.
- **Caveat (observed):** a `BLOOD_DB` directory is bound to the workspace it was first used from. Separate temp probe packages need their own DB path (for example `...\db-agent1-probe`); reusing the repository workspace DB from a temp package fails with `BLOOD_DB '...' belongs to workspace ...; use a fresh --db or run blood load . ...`.
- If a tool ignores these variables and writes to `C:`, stop and report it.

### 6.2 Blood toolchain/build/test variables (from `blood build -h`, `blood test -h`, `blood guide packages`, and the native build error hint)

| Variable | Purpose | Notes |
|---|---|---|
| `BLOOD_CC` | Path to the `clang.exe` executable used for native emission | Suggested by Blood's own "could not start clang.exe" hint; unset today. |
| `BLOOD_TOOLCHAIN` | Override the `toolchain: "0.0.27"` pin (`local` ignores the pin) | Do not use to bypass the pin in normal work. |
| `BLOOD_TOOLCHAIN_AUTO=1` | Skip toolchain switch prompts | Downloads/default switching are unsupported on Windows per `blood guide packages`; install versions yourself. |
| `BLOOD_OFFLINE=1`, `--offline`, `--frozen` | Refuse downloads / toolchain prompts | Use for reproducible offline runs. |
| `BLOOD_STD_STORE` | Path to precompiled `std` store; `0`/`off`/blank disables | Leave unset for normal use. |
| `BLOOD_PKG_CACHE` | Package cache location (outside checkout) | Set to E: per §6.1; the cache env var name is observed in `blood guide packages`; `BLOOD_CACHE_DIR` and `BLOOD_DB` are the values mandated by `AGENTS.md`. |
| `BLOOD_JOBS=N` | Parallel compiler workers | Optional. |
| `BLOOD_CPU=native\|generic\|none\|CPU` | Target CPU override for `blood build` | Optional. |
| `BLOOD_TEST_CC=clang\|libllvm` | Test compiler backend selection | Native tests only; blocked today. |
| `BLOOD_TEST_VM=1` | Use the VM lane for pure tests (same as `--engine vm`) | Useful for pure-logic tests. |
| `BLOOD_TEST_TIMEOUT_MS=MS` | Default per-test timeout | Optional. |

Only the E:-only storage variables are operationally required today. No toolchain variable is globally set on the build machine.

## 7. Verification checklist

| Check | Command | Current state |
|---|---|---|
| Blood version matches pin | `blood --version` → `blood 0.0.27 (#7bcb4607, store vintage #b6a0044a)` | **VERIFIED** |
| Stock package typechecks | `blood check` → `ok: check` | **VERIFIED** |
| Stock package lints clean | `blood lint` → `ok: 0 lint findings` | **VERIFIED** |
| Pure-logic tests execute | `blood test --engine vm` → `executed=1 passed=1 failed=0` | **VERIFIED** |
| Clang available | `clang.exe --version` (≥ 16) and `blood build` exit 0 | **UNTESTED / BLOCKED** |
| MSVC Build Tools + Windows SDK available | `vswhere`, Windows Kits present, native link succeeds | **UNTESTED / BLOCKED** |
| Native test executes | `blood test` (native) → `executed>=1 passed>=1 failed=0` | **UNTESTED / BLOCKED** |
| Native binary runs | `blood run` in a temp package | **UNTESTED / BLOCKED** |
| SDL3 dev SDK present and pinned | headers/library/version macros match BE-002 pin | **UNTESTED / BLOCKED** |
| SDL3 FFI links and runs | BE-003 external call smoke test | **UNTESTED / BLOCKED** |
| SDL window/events | BE-005 smoke test | **UNTESTED / BLOCKED** |
| SDL_GPU device/swapchain/frame | BE-006..BE-008 | **UNTESTED / BLOCKED** |

## 8. What an agent can do today

- Run `blood check`, `blood lint`, and `blood test --engine vm` on pure-logic Blood code (with the §6.1 environment).
- Typecheck FFI declarations (`extern service`, `ffi: Ffi { symbols: [...] }`) with `blood check`, but not link or execute them.
- Write contracts, schemas, pure logic, and platform/renderer proposals.
- Do **not** claim native builds, FFI runtime behavior, SDL3, or SDL_GPU behavior as verified.
- Do **not** install LLVM, MSVC Build Tools, Windows SDK, or SDL3 without human go-ahead.

## 9. Related documents

- `AGENTS.md` — repository rules and storage rule.
- `docs/contracts/m0_spike_contract.md` — M0 build/toolchain and platform↔graphics contract.
- `docs/proposals/platform_graphics_boundary.md` — draft platform ↔ renderer boundary (awaiting Agent 3 review and Agent 0 approval).
- `ADR/0001-native-platform-and-sdl.md`, `ADR/0002-renderer-architecture.md` — toolchain/FFI/SDL3 and renderer decisions.

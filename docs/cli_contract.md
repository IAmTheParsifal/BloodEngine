# BloodEngine CLI Contract

- **Owner:** Agent 1 (`blood-platform`) — `tools/cli/` and CLI contract per `AGENTS.md` / `AGENT_ROLES_AND_PROMPTS.md`.
- **Status:** Implemented for the pure-logic framework slice (BE-100/BE-109 pre-work): command dispatch, `help`, `version`, `--format text|json`, JSON diagnostics envelope and stable exit codes. Planned commands are documented here but **not implemented** in this build; invoking them fails closed.
- **Package:** `tools/cli/` — Blood package `bloodengine_cli`, namespace `bloodengine_cli`, depends on `core` (`engine/core`).
- **Related:** `IMPLEMENTATION_PLAN.md` §8 Epic 06 and §10.3 (error contract), `ADR 0003` (shared error vocabulary and JSON envelope shape), `docs/setup.md` (toolchain status).

## 1. Purpose

Give humans and agents one deterministic, scriptable entry point (`bloodengine <command>`) for creating, validating, building, running, inspecting and testing BloodEngine projects. Every command reports a stable exit code and, in JSON mode, a machine-readable envelope that is valid on success and on failure.

This slice is a **pure library**: there is no native executable entry (`main`), no stdio/file-system wiring and no real command implementation yet. Native compilation is blocked by the missing toolchain (`docs/setup.md`); the library is designed so a thin native entry can call it once the toolchain exists (§8).

## 2. Command status matrix

Implemented now:

| Command | Status | Summary |
|---|---|---|
| `help` | **Implemented** | Prints usage, implemented commands, planned commands and the contract path. Aliases: `--help`, `-h`. |
| `version` | **Implemented** | Prints the CLI version (`bloodengine 0.1.0`). Alias: `--version`. |

Planned commands — documented in `IMPLEMENTATION_PLAN.md` §8 Epic 06, **not implemented** in this build. The binary never pretends to implement them: each returns `success: false`, exit code `2`, `NOT_FOUND` and a message saying it is planned but not implemented.

| Command | Status | Target task | Owner | Plan dependencies |
|---|---|---|---|---|
| `new` | Planned, not implemented | BE-100 | Platform | BE-001, BE-030 |
| `build` | Planned, not implemented | BE-101 | Platform | BE-002, BE-009 |
| `run` | Planned, not implemented | BE-102 | Platform | BE-101, BE-011 |
| `test` | Planned, not implemented | BE-103 | Platform | BE-009, BE-019 |
| `check` | Planned, not implemented | BE-104 | Platform | BE-101 |
| `validate` | Planned, not implemented | BE-105 | Platform | BE-031, BE-036, BE-041 |
| `inspect` | Planned, not implemented | BE-106 | Platform | BE-033, BE-037 |
| `capture` | Planned, not implemented | BE-107 | Platform + Graphics | BE-102, BE-055 |
| `profile` | Planned, not implemented | BE-108 | Platform + Runtime | BE-102, BE-029 |

Related planned tasks: **BE-109** (JSON diagnostics format, Platform + Core, depends on BE-014) — the envelope in §5 is the framework slice of BE-109 and uses `core.Error` / `core.ErrorCode`; **BE-110** (`inspect` scene output) and **BE-111** (`inspect` asset output) build on BE-106.

Each planned command's arguments, result `data` fields, mutation behavior and exit codes must be added to this contract in the same change that implements it.

## 3. Argument syntax and global flags

Arguments are parsed left to right; the first error stops parsing.

```text
bloodengine help        [--format text|json]
bloodengine -h          [--format text|json]
bloodengine --help      [--format text|json]
bloodengine version     [--format text|json]
bloodengine --version   [--format text|json]
bloodengine <known-planned-command> [--format text|json]   # fails NOT_FOUND, exit 2
```

- **One command per invocation.** The first positional token is the command name. A second command, alias or extra positional token is `INVALID_ARGUMENT` (`unexpected argument '<token>'`).
- **Command names are case-sensitive** (`version`, not `Version`).
- **Flags may appear before or after the command** (`--format json version` equals `version --format json`).
- **`--format <text|json>`** — global output format. Default `text`. At most once per invocation; a duplicate is `INVALID_ARGUMENT` (`duplicate --format flag`). A missing value is `INVALID_ARGUMENT` (`missing value for --format`); an unknown value is `INVALID_ARGUMENT` (`unknown format '<value>'`).
- **`--format=<value>` is not accepted** (it is treated as an unknown flag); use `--format json`.
- **`--help` / `-h` and `--version`** are command aliases for `help` and `version`. They cannot be combined with another command or alias.
- **Unknown flags** (any token starting with `-` that is not `-h`, `--help`, `--version` or `--format`) are `INVALID_ARGUMENT` (`unknown flag '<token>'`). There is no `--` end-of-options marker and no other short flag.
- **No command** (`bloodengine` with no arguments, or only `--format`) is `INVALID_ARGUMENT` (`missing command`).
- No environment variables, configuration files, terminal width or locale affect parsing or output.

## 4. Exit codes

| Exit code | Meaning | Emitted when |
|---|---|---|
| `0` | Success | A command ran and succeeded (`help`, `version`). |
| `1` | Command execution / validation failure | Reserved for implemented commands that ran but failed (e.g. invalid project data, failed build). **Not emitted in this slice.** |
| `2` | Usage / command unavailable | Missing command, unknown command, planned-but-unimplemented command, unknown flag, unexpected extra argument, missing/duplicate/unknown `--format` value. |

Only `0`, `1` and `2` are valid exit codes. Unknown and unimplemented commands never return `0`. In this slice the library returns the code in `CliOutput.exit_code`; the future executable entry maps it to the process exit status.

## 5. Output streams and JSON envelope

### 5.1 stdout / stderr rules

| Mode | Outcome | stdout | stderr |
|---|---|---|---|
| `text` | Success | Command result text, ending with `\n`. | Empty. |
| `text` | Failure | Empty. | Human diagnostic: `error [<CODE>]: <message>\n`, followed by `suggestion: <text>\n` when a suggestion exists. |
| `json` | Success | Exactly one JSON envelope object (no trailing newline). | Empty. |
| `json` | Failure | Exactly one JSON envelope object with `"success": false` (no trailing newline). | Empty. |

- Output is deterministic: identical arguments produce identical `stdout`, `stderr` and `exit_code`. No ANSI color codes, timestamps, paths outside the arguments, or terminal-dependent wrapping.
- JSON output is a single line; in JSON mode human diagnostics are never written to stdout or stderr outside the envelope.
- **Format active during an error:** the output format is whatever `--format` parsed successfully before the error occurred (default `text`). Therefore:
  - `bloodengine --format json bogus` → JSON error envelope on stdout.
  - `bloodengine --format xml version` → text diagnostic on stderr (the value is invalid, so text remains active).
  - `bloodengine --format json version --format xml` → JSON error envelope (a valid JSON format was already active).
  - `bloodengine --format json --format text version` → JSON error envelope (`duplicate --format flag`; JSON was the active format when the duplicate was rejected).

### 5.2 Envelope schema

Top-level JSON object. Field order is fixed as listed:

| Field | Type | Presence | Meaning |
|---|---|---|---|
| `success` | boolean | always | `true` iff exit code is `0`. |
| `command` | string | always | Resolved command name (`help`, `version`), the raw requested token for an unknown or planned command, or `""` when no command was parsed. |
| `errors` | array of Diagnostic | always | Empty array on success; one object per error. |
| `warnings` | array of Diagnostic | always | Empty array in this slice; future commands may add warnings. |
| `data` | object | always | Command result data (§5.4); `{}` on failure or when there is no result data. |

**Diagnostic object** (element of `errors` or `warnings`), field order as listed:

| Field | Type | Presence | Meaning |
|---|---|---|---|
| `code` | string | always | Stable UPPER_SNAKE code from `core.ErrorCode.as_str()` (`engine/core/lib.blood`). |
| `severity` | string | always | `"error"` or `"warning"`. Only `"error"` is emitted in this slice. |
| `message` | string | always | Human-readable description. Stable enough to read, **not** a machine-matching interface — match `code` instead. |
| `suggestion` | string | omitted when absent | Actionable recovery hint. |
| `context` | object | omitted when all context fields are absent | Structured location context. |

**Context object** (inside a Diagnostic), all fields optional and omitted when absent, order as listed: `file`, `field`, `entity`, `component`, `asset` (all strings). These correspond to `core.ErrorContext` fields.

### 5.3 Examples

Version success, JSON (`bloodengine version --format json`, exact stdout):

```json
{"success":true,"command":"version","errors":[],"warnings":[],"data":{"version":"0.1.0"}}
```

Version success, text (`bloodengine version`, exact stdout, exit 0):

```text
bloodengine 0.1.0
```

Help success, JSON (`bloodengine help --format json`, exact stdout):

```json
{"success":true,"command":"help","errors":[],"warnings":[],"data":{"commands":[{"name":"help","summary":"Show this help."},{"name":"version","summary":"Print the CLI version."}],"planned_commands":["new","build","run","test","check","validate","inspect","capture","profile"]}}
```

Unknown command failure, JSON (`bloodengine bogus --format json`, exact stdout, exit 2, stderr empty):

```json
{"success":false,"command":"bogus","errors":[{"code":"NOT_FOUND","severity":"error","message":"unknown command 'bogus'","suggestion":"Run 'bloodengine help' to list implemented commands."}],"warnings":[],"data":{}}
```

Planned-but-unimplemented command failure, JSON (`bloodengine validate --format json`, exact stdout, exit 2, stderr empty):

```json
{"success":false,"command":"validate","errors":[{"code":"NOT_FOUND","severity":"error","message":"command 'validate' is planned but not implemented in this build","suggestion":"See docs/cli_contract.md for the command status matrix and target task IDs."}],"warnings":[],"data":{}}
```

Unknown flag failure, text (`bloodengine version --bogus`, exact stderr, exit 2, stdout empty):

```text
error [INVALID_ARGUMENT]: unknown flag '--bogus'
suggestion: Run 'bloodengine help' to list implemented commands and global flags.
```

Diagnostic with context (future commands; shape fixed now), JSON:

```json
{"success":false,"command":"validate","errors":[{"code":"NOT_FOUND","severity":"error","message":"asset missing","suggestion":"Add the asset entry.","context":{"file":"assets/manifest.json","field":"assets"}}],"warnings":[],"data":{}}
```

### 5.4 `data` contents by command

| Command | Outcome | `data` |
|---|---|---|
| `version` | success | `{"version": "0.1.0"}` — matches `bloodengine_cli.VERSION` / `tools/cli/package.blood`. |
| `help` | success | `{"commands": [{"name": "help", "summary": "Show this help."}, {"name": "version", "summary": "Print the CLI version."}], "planned_commands": ["new", "build", "run", "test", "check", "validate", "inspect", "capture", "profile"]}` — `commands` is alphabetical; `planned_commands` follows `IMPLEMENTATION_PLAN.md` order. |
| any | failure | `{}`. |

## 6. Error and warning code policy

- Codes reuse the shared vocabulary `core.ErrorCode.as_str()` (`engine/core/lib.blood`, ADR 0003): stable UPPER_SNAKE strings shared by core, runtime and CLI. Do not invent ad-hoc strings at call sites.
- Codes emitted in this slice:

| Code | Severity | When |
|---|---|---|
| `NOT_FOUND` | `error` | Unknown command; known planned command that is not implemented in this build. |
| `INVALID_ARGUMENT` | `error` | Missing command, unknown flag, unexpected extra argument, missing/duplicate `--format` value, unknown `--format` value. |

- **CLI-only codes** (codes not in `core.ErrorCode`) require documentation in this file **and Agent 0 approval** before they are emitted. Prefer adding a `core.ErrorCode` variant (Agent 2 owns `engine/core/lib.blood`) so the vocabulary stays shared.
- `severity` is `"error"` or `"warning"`. Warnings use the same Diagnostic shape in `warnings[]`; commands must not report a failure only as a warning (`success` and exit code must reflect failures).
- Every error has a non-empty `message`; `suggestion` is optional and actionable; `context` carries file/field/entity/component/asset where available (ADR 0004 data-format errors, §10.3 error contract).
- Message and suggestion text may change without notice; `code`, `severity`, `success`, exit code and `command` are the stable machine interface.

## 7. Mutation rule

- Commands must not modify project files, caches or other persistent state unless the command name and this document make the mutation explicit.
- `version` and `help` (and their aliases) are strictly read-only. The `run` library function performs no I/O at all.
- Future mutating commands must document their outputs, overwrite rules and failure behavior here before being implemented: `new` (creates a project), `build` (writes build outputs), `capture` (writes a frame/viewport file), `test`/`run`/`profile` (may write temporary runtime artifacts, which must be documented).

## 8. Library surface and native entry (future)

Public API in `tools/cli/cli.blood` (namespace `bloodengine_cli`):

```blood
pub const VERSION: str = "0.1.0"          // must match tools/cli/package.blood version

@derive(Copy, Eq, Hash, Show)
pub enum OutputFormat { Text, Json }

@derive(Eq, Show)
pub struct CliOutput {
    pub exit_code: u8
    pub stdout: str
    pub stderr: str
}

pub fn run(args: Vec<str>) -> CliOutput
```

- `run(args)` takes the argument vector **without** the program name (`argv[1..]`), performs no I/O and returns `exit_code`, `stdout` and `stderr` strings exactly as specified above.
- A future native entry (out of scope for this slice; blocked by the native toolchain) will provide `main`, read process arguments, call `run`, write `stdout` to standard output and `stderr` to standard error, and exit with `exit_code`. It must not add parsing logic outside `run`.
- Tests: `tools/cli/cli_tests.blood` (run with `blood test --engine vm`; see `docs/setup.md`).

## 9. Open items / follow-ups

- Native executable entry (`main`), `Stdio` wiring and packaging are not implemented (toolchain blocked; see `docs/setup.md`).
- Command implementations (`new`, `build`, `run`, `test`, `check`, `validate`, `inspect`, `capture`, `profile`) belong to BE-100..BE-108 and require their listed plan dependencies; each must extend this contract before landing.
- Full BE-109 diagnostics integration across core/runtime diagnostics is pending BE-014 and command implementations; the JSON envelope and diagnostic shape here are the contract those commands must use.
- Project discovery rules (locating a project root/manifest and how `--project`-style arguments behave) are not defined yet; they will be specified with BE-100/BE-104.

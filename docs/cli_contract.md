# BloodEngine CLI Contract

- **Owner:** Agent 1 (`blood-platform`) — `tools/cli/` and CLI contract per `AGENTS.md` / `AGENT_ROLES_AND_PROMPTS.md`.
- **Status:** Implemented for the pure-logic slice (BE-100/BE-109 pre-work and BE-105/106 scene slice): command dispatch, `help`, `version`, `validate`, `inspect`, `--format text|json`, `--strict`, JSON diagnostics envelope (errors + warnings) and stable exit codes. Input is injected text (no stdio/file-system wiring yet). Remaining planned commands are documented here but **not implemented**; invoking them fails closed.
- **Package:** `tools/cli/` — Blood package `bloodengine_cli`, namespace `bloodengine_cli`, depends on `core` (`engine/core`), `math` (`engine/math`) and `scene` (`engine/scene`).
- **Related:** `IMPLEMENTATION_PLAN.md` §8 Epic 06 and §10.3 (error contract), `ADR 0003` (shared error vocabulary and JSON envelope shape), `ADR 0004` (data formats), `docs/scene_format.md` (scene v1 JSON), `docs/setup.md` (toolchain status).

## 1. Purpose

Give humans and agents one deterministic, scriptable entry point (`bloodengine <command>`) for creating, validating, building, running, inspecting and testing BloodEngine projects. Every command reports a stable exit code and, in JSON mode, a machine-readable envelope that is valid on success and on failure.

This slice is a **pure library**: there is no native executable entry (`main`), no stdio/file-system wiring. `validate` and `inspect` operate on scene JSON text injected through `run_with_input(args, input)`, using the `scene` package (`docs/scene_format.md`). Native compilation is blocked by the missing toolchain (`docs/setup.md`); the library is designed so a thin native entry calls it once the toolchain exists (§8).

## 2. Command status matrix

Implemented now:

| Command | Status | Summary |
|---|---|---|
| `help` | **Implemented** | Prints usage, implemented commands, planned commands and the contract path. Aliases: `--help`, `-h`. |
| `inspect` | **Implemented** (scene JSON slice of BE-106) | Parses injected scene JSON leniently and prints a deterministic scene summary: format version, scene name, entities (id, display name, parent, Transform/Sprite components) and hierarchy (roots, children). |
| `validate` | **Implemented** (scene JSON slice of BE-105) | Parses injected scene JSON; lenient by default (unknown fields/components become warnings, exit 0), `--strict` rejects them (exit 1). Invalid scene JSON fails with exit 1 and structured errors. |
| `version` | **Implemented** | Prints the CLI version (`bloodengine 0.1.0`). Alias: `--version`. |

The `validate`/`inspect` slices cover scene JSON only. Project manifests, asset references/assets and cross-file checks remain with the full BE-105/BE-106 scope after BE-036/BE-037/BE-041. Scene inspection output (BE-110) is provided by `inspect`.

Planned commands — documented in `IMPLEMENTATION_PLAN.md` §8 Epic 06, **not implemented** in this build. The binary never pretends to implement them: each returns `success: false`, exit code `2`, `NOT_FOUND` and a message saying it is planned but not implemented.

| Command | Status | Target task | Owner | Plan dependencies |
|---|---|---|---|---|
| `new` | Planned, not implemented | BE-100 | Platform | BE-001, BE-030 |
| `build` | Planned, not implemented | BE-101 | Platform | BE-002, BE-009 |
| `run` | Planned, not implemented | BE-102 | Platform | BE-101, BE-011 |
| `test` | Planned, not implemented | BE-103 | Platform | BE-009, BE-019 |
| `check` | Planned, not implemented | BE-104 | Platform | BE-101 |
| `capture` | Planned, not implemented | BE-107 | Platform + Graphics | BE-102, BE-055 |
| `profile` | Planned, not implemented | BE-108 | Platform + Runtime | BE-102, BE-029 |

Related tasks: **BE-109** (JSON diagnostics format, Platform + Core, depends on BE-014) — the envelope in §5 is the framework slice of BE-109 and uses `core.Error` / `core.ErrorCode`; **BE-111** (`inspect` asset output) builds on BE-106.

Each remaining command's arguments, result `data` fields, mutation behavior and exit codes must be added to this contract in the same change that implements it.

## 3. Argument syntax and global flags

Arguments are parsed left to right; the first error stops parsing.

```text
bloodengine help        [--format text|json]
bloodengine -h          [--format text|json]
bloodengine --help      [--format text|json]
bloodengine version     [--format text|json]
bloodengine --version   [--format text|json]
bloodengine validate    [--strict] [--format text|json]
bloodengine inspect     [--format text|json]
bloodengine <known-planned-command> [--format text|json]   # fails NOT_FOUND, exit 2
```

- **One command per invocation.** The first positional token is the command name. A second command, alias or extra positional token is `INVALID_ARGUMENT` (`unexpected argument '<token>'`).
- **Command names are case-sensitive** (`version`, not `Version`).
- **Flags may appear before or after the command** (`--format json validate` equals `validate --format json`; `--strict validate` equals `validate --strict`).
- **`--format <text|json>`** — global output format. Default `text`. At most once per invocation; a duplicate is `INVALID_ARGUMENT` (`duplicate --format flag`). A missing value is `INVALID_ARGUMENT` (`missing value for --format`); an unknown value is `INVALID_ARGUMENT` (`unknown format '<value>'`).
- **`--format=<value>` is not accepted** (it is treated as an unknown flag); use `--format json`.
- **`--strict`** — scene validation policy for `validate` only. At most once per invocation; a duplicate is `INVALID_ARGUMENT` (`duplicate --strict flag`). With another implemented command (`help`, `version`, `inspect`) it is `INVALID_ARGUMENT` (`flag '--strict' is only valid for 'validate'`, exit 2). Planned and unknown commands report their command error instead (`NOT_FOUND`).
- **`--help` / `-h` and `--version`** are command aliases for `help` and `version`. They cannot be combined with another command or alias.
- **Unknown flags** (any token starting with `-` that is not `-h`, `--help`, `--version`, `--format` or `--strict`) are `INVALID_ARGUMENT` (`unknown flag '<token>'`). There is no `--` end-of-options marker and no other short flag.
- **No command** (`bloodengine` with no arguments, or only `--format`/`--strict`) is `INVALID_ARGUMENT` (`missing command`).
- No environment variables, configuration files, terminal width or locale affect parsing or output.

### 3.1 Input model (`validate`, `inspect`)

There is no file or stdin I/O in the library:

- `run(args)` has no input. Calling `validate` or `inspect` through `run` fails after argument parsing with exit code `2`, `INVALID_ARGUMENT`, message `command '<command>' requires scene JSON input`, and a suggestion to call `run_with_input`. Flag errors are reported before the missing-input check. (`run` keeps working for `help`, `version`, unknown and planned commands; input is not needed.)
- `run_with_input(args, input)` supplies the scene JSON text for `validate` and `inspect`. For `help`, `version`, unknown and planned commands the input is ignored and behavior is identical to `run(args)`.
- An **empty string** supplied through `run_with_input` is valid input and is parsed: it fails with exit code `1` and `MALFORMED_JSON`, not a usage error.
- **Input label:** all parse/validation diagnostics carry `context.file = "<stdin>"` (there is no `--file` label flag yet). A future native entry passes stdin or file text to `run_with_input`; a `--file NAME` label flag can be added when file wiring lands, and this contract must be updated with it.

## 4. Exit codes

| Exit code | Meaning | Emitted when |
|---|---|---|
| `0` | Success | `help`, `version`; `validate`/`inspect` parsed a valid scene (lenient warnings allowed). |
| `1` | Command execution / validation failure | `validate`/`inspect` invalid scene JSON (`MALFORMED_JSON`, `MISSING_FIELD`, `MALFORMED_FIELD`, `UNSUPPORTED_VERSION`, `DUPLICATE_ID`, `INVALID_PARENT`, `CYCLE_DETECTED`); `validate --strict` rejecting an unknown field/component (`UNKNOWN_FIELD`, `UNKNOWN_COMPONENT`). |
| `2` | Usage / command unavailable | Missing command, unknown command, planned-but-unimplemented command, unknown flag, unexpected extra argument, missing/duplicate/unknown `--format` value, duplicate `--strict`, `--strict` outside `validate`, `validate`/`inspect` called without input via `run`. |

Only `0`, `1` and `2` are valid exit codes. Unknown and unimplemented commands never return `0`. The library returns the code in `CliOutput.exit_code`; the future executable entry maps it to the process exit status.

## 5. Output streams and JSON envelope

### 5.1 stdout / stderr rules

| Mode | Outcome | stdout | stderr |
|---|---|---|---|
| `text` | Success | Command result text, ending with `\n`. | Empty when there are no warnings; otherwise one `warning [<CODE>]: <message>\n` per warning (plus `suggestion: <text>\n` when present). |
| `text` | Failure (exit 1 or 2) | Empty. | Human error diagnostic: `error [<CODE>]: <message>\n`, followed by `suggestion: <text>\n` when a suggestion exists. |
| `json` | Success | Exactly one JSON envelope object (no trailing newline). | Empty. |
| `json` | Failure (exit 1 or 2) | Exactly one JSON envelope object with `"success": false` (no trailing newline). | Empty. |

- Output is deterministic: identical arguments and input produce identical `stdout`, `stderr` and `exit_code`. No ANSI color codes, timestamps, paths outside the arguments, or terminal-dependent wrapping.
- JSON output is a single line; in JSON mode human diagnostics are never written to stdout or stderr outside the envelope.
- In text mode warnings are diagnostics and go to stderr; the command still succeeds with exit code `0`.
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
| `command` | string | always | Resolved command name (`help`, `inspect`, `validate`, `version`), the raw requested token for an unknown or planned command, or `""` when no command was parsed. |
| `errors` | array of Diagnostic | always | Empty array on success; one object per error. Scene parsing stops at the first error, so current failures carry one error; usage failures carry one error. If `errors` is non-empty, `success` is `false` and the exit code is non-zero. |
| `warnings` | array of Diagnostic | always | Empty for `help`/`version` and on failure; for successful `validate`/`inspect` it holds the scene parser's `UNKNOWN_FIELD` / `UNKNOWN_COMPONENT` warnings in parse order. |
| `data` | object | always | Command result data (§5.4); `{}` on failure or when there is no result data. |

**Diagnostic object** (element of `errors` or `warnings`), field order as listed:

| Field | Type | Presence | Meaning |
|---|---|---|---|
| `code` | string | always | Stable UPPER_SNAKE code from `core.ErrorCode.as_str()` (`engine/core/lib.blood`). |
| `severity` | string | always | `"error"` for `errors[]`; `"warning"` for `warnings[]`. |
| `message` | string | always | Human-readable description. Stable enough to read, **not** a machine-matching interface — match `code` instead. |
| `suggestion` | string | omitted when absent | Actionable recovery hint. |
| `context` | object | omitted when all context fields are absent | Structured location context. |

**Context object** (inside a Diagnostic), all fields optional and omitted when absent, order as listed: `file`, `field`, `entity`, `component`, `asset` (all strings). These correspond to `core.ErrorContext` fields. For `validate`/`inspect` scene diagnostics: `file` is `"<stdin>"`; `field` is the dotted scene path (e.g. `version`, `entities[0].id`, `entities[0].components.Light`); `entity` is set once the entity id is known; `component` is set for component-level warnings/errors.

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
{"success":true,"command":"help","errors":[],"warnings":[],"data":{"commands":[{"name":"help","summary":"Show this help."},{"name":"inspect","summary":"Inspect scene JSON and print entities, components and hierarchy."},{"name":"validate","summary":"Validate scene JSON; --strict rejects unknown fields and components."},{"name":"version","summary":"Print the CLI version."}],"planned_commands":["new","build","run","test","check","capture","profile"]}}
```

Unknown command failure, JSON (`bloodengine bogus --format json`, exact stdout, exit 2, stderr empty):

```json
{"success":false,"command":"bogus","errors":[{"code":"NOT_FOUND","severity":"error","message":"unknown command 'bogus'","suggestion":"Run 'bloodengine help' to list implemented commands."}],"warnings":[],"data":{}}
```

Planned-but-unimplemented command failure, JSON (`bloodengine build --format json`, exact stdout, exit 2, stderr empty):

```json
{"success":false,"command":"build","errors":[{"code":"NOT_FOUND","severity":"error","message":"command 'build' is planned but not implemented in this build","suggestion":"See docs/cli_contract.md for the command status matrix and target task IDs."}],"warnings":[],"data":{}}
```

Unknown flag failure, text (`bloodengine version --bogus`, exact stderr, exit 2, stdout empty):

```text
error [INVALID_ARGUMENT]: unknown flag '--bogus'
suggestion: Run 'bloodengine help' to list implemented commands and global flags.
```

Validate lenient success with warnings, JSON (`run_with_input(["validate", "--format", "json"], input)` where `input` is `{"version":1,"name":"WarnScene","extra":true,"entities":[{"id":"a","components":{"Light":{"intensity":3},"Transform":{"translation":[1,2,3]}}}]}`, exact stdout, exit 0, stderr empty):

```json
{"success":true,"command":"validate","errors":[],"warnings":[{"code":"UNKNOWN_FIELD","severity":"warning","message":"unknown field 'extra'","context":{"file":"<stdin>","field":"extra"}},{"code":"UNKNOWN_COMPONENT","severity":"warning","message":"unknown component 'Light'","context":{"file":"<stdin>","field":"entities[0].components.Light","entity":"a","component":"Light"}}],"data":{"format_version":1,"name":"WarnScene","entity_count":1,"component_counts":{"transform":1,"sprite":0},"warning_count":2}}
```

Same input, text mode (`run_with_input(["validate"], input)`, exact stdout on stdout and warning lines on stderr, exit 0):

```text
valid scene 'WarnScene' (format 1)
entities: 1
components: transform=1 sprite=0
warnings: 2
```

```text
warning [UNKNOWN_FIELD]: unknown field 'extra'
warning [UNKNOWN_COMPONENT]: unknown component 'Light'
```

Validate strict rejection, JSON (`run_with_input(["validate", "--strict", "--format", "json"], input)` with the warning input above, exact stdout, exit 1, stderr empty):

```json
{"success":false,"command":"validate","errors":[{"code":"UNKNOWN_FIELD","severity":"error","message":"unknown field 'extra'","context":{"file":"<stdin>","field":"extra"}}],"warnings":[],"data":{}}
```

Validate missing required field, JSON (`run_with_input(["validate", "--format", "json"], "{\"version\":1,\"name\":\"S\"}")`, exact stdout, exit 1, stderr empty):

```json
{"success":false,"command":"validate","errors":[{"code":"MISSING_FIELD","severity":"error","message":"missing required field 'entities'","context":{"file":"<stdin>","field":"entities"}}],"warnings":[],"data":{}}
```

Inspect success, text (`run_with_input(["inspect"], input)` where `input` is `{"version":1,"name":"MainScene","entities":[{"id":"player","name":"Player","components":{"Transform":{"translation":[1.5,2,-3],"rotation":[0,0,0,2],"scale":[2,2,2]},"Sprite":{"asset":"player_texture"}}},{"id":"world","components":{"Transform":{"translation":[10,0,0],"rotation":[0,0,3,4],"scale":[1,1,1]}}},{"id":"child","parent":"player","components":{}}]}`, exact stdout, exit 0, stderr empty):

```text
scene 'MainScene' (format 1)
entities: 3
warnings: 0
entity child parent=player
entity player name='Player'
  transform translation=[1.5,2.0,-3.0] rotation=[0.0,0.0,0.0,1.0] scale=[2.0,2.0,2.0]
  sprite asset=player_texture
entity world
  transform translation=[10.0,0.0,0.0] rotation=[0.0,0.0,0.6,0.8] scale=[1.0,1.0,1.0]
roots: player, world
children: player -> child
```

Same scene, inspect JSON (`run_with_input(["inspect", "--format", "json"], input)`, exact stdout, exit 0, stderr empty):

```json
{"success":true,"command":"inspect","errors":[],"warnings":[],"data":{"format_version":1,"name":"MainScene","entity_count":3,"warning_count":0,"entities":[{"id":"child","parent":"player"},{"id":"player","name":"Player","transform":{"translation":[1.5,2.0,-3.0],"rotation":[0.0,0.0,0.0,1.0],"scale":[2.0,2.0,2.0]},"sprite":{"asset":"player_texture"}},{"id":"world","transform":{"translation":[10.0,0.0,0.0],"rotation":[0.0,0.0,0.6,0.8],"scale":[1.0,1.0,1.0]}}],"hierarchy":{"roots":["player","world"],"children":[{"parent":"player","children":["child"]}]}}}
```

`validate`/`inspect` without input, JSON (`bloodengine inspect --format json`, exact stdout, exit 2, stderr empty):

```json
{"success":false,"command":"inspect","errors":[{"code":"INVALID_ARGUMENT","severity":"error","message":"command 'inspect' requires scene JSON input","suggestion":"Call run_with_input(args, input) with the scene JSON text; the native entry passes stdin or file content."}],"warnings":[],"data":{}}
```

### 5.4 `data` contents by command

| Command | Outcome | `data` |
|---|---|---|
| `version` | success | `{"version":"0.1.0"}` — matches `bloodengine_cli.VERSION` / `tools/cli/package.blood`. |
| `help` | success | `{"commands":[{"name":"help","summary":"Show this help."},{"name":"inspect","summary":"Inspect scene JSON and print entities, components and hierarchy."},{"name":"validate","summary":"Validate scene JSON; --strict rejects unknown fields and components."},{"name":"version","summary":"Print the CLI version."}],"planned_commands":["new","build","run","test","check","capture","profile"]}` — `commands` is alphabetical; `planned_commands` follows `IMPLEMENTATION_PLAN.md` order. |
| `validate` | success | `{"format_version":1,"name":"<scene name>","entity_count":<n>,"component_counts":{"transform":<n>,"sprite":<n>},"warning_count":<n>}` — `format_version` is the scene format version accepted by the parser (`scene.FORMAT_VERSION`, currently `1`); component counts count entities that have the component. |
| `inspect` | success | `{"format_version":1,"name":"<scene name>","entity_count":<n>,"warning_count":<n>,"entities":[...],"hierarchy":{"roots":[...],"children":[...]}}` — shape below. |
| any | failure | `{}`. |

**`inspect` `entities` element** (field order as listed; optional fields omitted when absent):

| Field | Type | Presence | Meaning |
|---|---|---|---|
| `id` | string | always | Entity id. |
| `name` | string | when present | Display name from the scene. |
| `parent` | string | when present | Parent entity id. |
| `transform` | object | when present | `{"translation":[x,y,z],"rotation":[x,y,z,w],"scale":[x,y,z]}` — `f32` values as parsed (rotation normalized). |
| `sprite` | object | when present | `{"asset":"<logical asset id>"}`. |

Entities are ordered by ascending `id` (byte-wise `std.text.cmp`), independent of input order. `hierarchy.roots` lists entities without a parent, sorted by ascending `id`. `hierarchy.children` lists one `{"parent":"<id>","children":["<id>",...]}` group per parent that has children, groups sorted by parent `id`, each `children` list sorted by ascending `id`.

**Text output formats:**

`validate` success (stdout; warnings, if any, on stderr per §5.1):

```text
valid scene '<scene name>' (format 1)
entities: <n>
components: transform=<n> sprite=<n>
warnings: <n>
```

`inspect` success (stdout; warnings, if any, on stderr per §5.1):

```text
scene '<scene name>' (format 1)
entities: <n>
warnings: <n>
entity <id>[ name='<name>'][ parent=<parent>]
  transform translation=[x,y,z] rotation=[x,y,z,w] scale=[x,y,z]
  sprite asset=<asset>
...
roots: <id>, ... | (none)
children: <parent> -> <id>, ... | (none)
```

- Entity lines are sorted by ascending `id`; the `name` part appears only when present, the `parent` part only when present.
- `transform` and `sprite` indented lines appear only when the entity has that component (`transform` before `sprite`).
- Number formatting uses the same `f32` JSON writer formatting as scene serialization (`docs/scene_format.md`), e.g. `[1.5,2.0,-3.0]`, `[0.0,0.0,0.0,1.0]`.
- `roots:` is `(none)` for a scene without root entities; `children:` is a single `(none)` line when there are no parent-child links, otherwise one `children: <parent> -> ...` line per parent group.
- Text output is human-oriented; JSON is the stable machine interface. Text values (names, ids, assets) are printed literally without escaping.

## 6. Error and warning code policy

- Codes reuse the shared vocabulary `core.ErrorCode.as_str()` (`engine/core/lib.blood`, ADR 0003): stable UPPER_SNAKE strings shared by core, runtime and CLI. Scene validation codes come from `scene.parse_scene_with` (`docs/scene_format.md`); the CLI does not invent ad-hoc strings.
- Codes emitted in this slice:

| Code | Severity | Exit | When |
|---|---|---|---|
| `NOT_FOUND` | `error` | `2` | Unknown command; known planned command that is not implemented in this build. |
| `INVALID_ARGUMENT` | `error` | `2` | Missing command, unknown flag, unexpected extra argument, missing/duplicate `--format` value, unknown `--format` value, duplicate `--strict`, `--strict` with `help`/`version`/`inspect`, `validate`/`inspect` without input via `run`. |
| `MALFORMED_JSON` | `error` | `1` | Input is not well-formed JSON. |
| `MISSING_FIELD` | `error` | `1` | Required scene field missing (`version`, `name`, `entities`, entity `id`, entity `components`, `Sprite.asset`). |
| `MALFORMED_FIELD` | `error` | `1` | Wrong JSON type/length/value in a scene field or component, empty required string, duplicate component key, zero quaternion. |
| `UNSUPPORTED_VERSION` | `error` | `1` | Scene `version` is an integer other than `1`. |
| `DUPLICATE_ID` | `error` | `1` | Two scene entities share an id. |
| `INVALID_PARENT` | `error` | `1` | Entity `parent` references an id not in the scene. |
| `CYCLE_DETECTED` | `error` | `1` | Entity is its own parent or part of a parent cycle. |
| `UNKNOWN_FIELD` | `warning` | `0` | Lenient scene parse ignored an unknown object field (`validate`, `inspect`). |
| `UNKNOWN_FIELD` | `error` | `1` | Strict `validate --strict` rejected an unknown object field. |
| `UNKNOWN_COMPONENT` | `warning` | `0` | Lenient scene parse ignored an unknown component name (`validate`, `inspect`). |
| `UNKNOWN_COMPONENT` | `error` | `1` | Strict `validate --strict` rejected an unknown component name. |

- **CLI-only codes** (codes not in `core.ErrorCode`) require documentation in this file **and Agent 0 approval** before they are emitted. Prefer adding a `core.ErrorCode` variant (Agent 2 owns `engine/core/lib.blood`) so the vocabulary stays shared.
- `severity` is `"error"` or `"warning"`. Warnings use the same Diagnostic shape in `warnings[]`; commands must not report a failure only as a warning (`success` and exit code must reflect failures).
- Every error has a non-empty `message`; `suggestion` is optional and actionable; `context` carries file/field/entity/component/asset where available (ADR 0004 data-format errors, §10.3 error contract). Scene parse errors currently carry no suggestion.
- On failure, `warnings` is empty (scene parsing stops at the first error and warnings are not returned with a failed parse).
- Message and suggestion text may change without notice; `code`, `severity`, `success`, exit code and `command` are the stable machine interface.

## 7. Mutation rule

- Commands must not modify project files, caches or other persistent state unless the command name and this document make the mutation explicit.
- `help`, `version`, `validate`, `inspect` and their aliases are strictly read-only. `run` and `run_with_input` perform no I/O at all; `validate`/`inspect` only parse the injected text.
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
pub fn run_with_input(args: Vec<str>, input: str) -> CliOutput
```

- `args` is the argument vector **without** the program name (`argv[1..]`). Both functions perform no I/O and return `exit_code`, `stdout` and `stderr` strings exactly as specified above.
- `run(args)` is `run_with_input` without input text: `validate`/`inspect` fail with the missing-input usage error (`INVALID_ARGUMENT`, exit 2).
- `run_with_input(args, input)` supplies the scene JSON text consumed by `validate` and `inspect` (input label `<stdin>`); other commands ignore `input`.
- A future native entry (out of scope for this slice; blocked by the native toolchain) will provide `main`, read process arguments plus stdin or file text, call `run_with_input`, write `stdout` to standard output and `stderr` to standard error, and exit with `exit_code`. It must not add parsing or validation logic outside the library.
- Tests: `tools/cli/cli_tests.blood` (run with `blood test --engine vm`; see `docs/setup.md`).

## 9. Open items / follow-ups

- Native executable entry (`main`), `Stdio` wiring, a `--file NAME` input label flag and packaging are not implemented (toolchain blocked; see `docs/setup.md`).
- `validate`/`inspect` currently cover scene JSON text only. Project manifest/asset-reference validation (full BE-105), asset inspection (BE-106/BE-111) and the other commands (`new`, `build`, `run`, `test`, `check`, `capture`, `profile` — BE-100..BE-104, BE-107, BE-108) remain planned; each must extend this contract before landing.
- Full BE-109 diagnostics integration across core/runtime diagnostics is pending BE-014 and command implementations; the JSON envelope and diagnostic shape here are the contract those commands must use.
- Project discovery rules (locating a project root/manifest and how `--project`-style arguments behave) are not defined yet; they will be specified with BE-100/BE-104.

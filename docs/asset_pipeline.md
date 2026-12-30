# Asset manifest and registry (v1)

The asset manifest (`engine/assets`) is a versioned JSON document (ADR 0004) that maps
stable logical asset IDs to relative source paths and asset types. It is described
mechanically by `schemas/asset_manifest.schema.json` (JSON Schema draft 2020-12) and
implemented as pure text-in/out logic with no file I/O.

## Example

```json
{
  "version": 1,
  "assets": [
    { "id": "player_texture", "type": "image", "source": "textures/player.png" },
    { "id": "music_theme", "type": "audio", "source": "audio/theme.ogg" },
    { "id": "hero_model", "type": "model", "source": "models/hero.glb" },
    { "id": "metal", "type": "material", "source": "materials/metal.json" },
    { "id": "ui_font", "type": "font", "source": "fonts/ui.ttf" }
  ]
}
```

`parse_manifest` followed by `serialize_manifest` produces the canonical compact form
(fixed field order, assets sorted by ascending `id`, no trailing newline):

```json
{"version":1,"assets":[{"id":"hero_model","type":"model","source":"models/hero.glb"},{"id":"metal","type":"material","source":"materials/metal.json"},{"id":"music_theme","type":"audio","source":"audio/theme.ogg"},{"id":"player_texture","type":"image","source":"textures/player.png"},{"id":"ui_font","type":"font","source":"fonts/ui.ttf"}]}
```

## Fields

| Field | Required | Notes |
|---|---|---|
| `version` | yes | Integer; only `1` is supported. Missing is `MISSING_FIELD`; non-integer/non-number is `MALFORMED_FIELD`; any other valid integer is `UNSUPPORTED_VERSION`. |
| `assets` | yes | Array of asset objects; may be empty. Parsing preserves input order in `AssetManifest.assets`; serialization sorts by `id`. |
| asset `id` | yes | Stable logical asset ID. Non-empty, at most 64 bytes, characters `[A-Za-z0-9_-]` only; see rules below. Unique within the manifest (`DUPLICATE_ID` on the later entry). |
| asset `type` | yes | Exact lowercase one of `image`, `audio`, `model`, `material`, `font`. Unknown type is `MALFORMED_FIELD`. |
| asset `source` | yes | Relative source path using `/` separators, 1..=512 bytes; see path and extension rules below. |

## Stable logical asset IDs

- IDs are what scenes and runtime code reference; source paths are only the current file
  location behind an ID.
- Charset: ASCII letters `A-Z`/`a-z`, digits `0-9`, underscore `_`, hyphen `-`; 1..=64 UTF-8
  bytes. IDs may start with a letter, digit, underscore or hyphen; dots, slashes,
  backslashes, whitespace and non-ASCII characters are rejected with `MALFORMED_FIELD`.
- Changing an asset's `source` (or even its file format within the same type) never
  changes its ID. Updating a manifest and rebuilding the registry keeps every ID-based
  lookup valid and returns the new source path; an older registry snapshot keeps resolving
  the old source under the same ID.

## Source path and extension rules

- Non-empty relative path, at most 512 bytes, using `/` as the separator.
- Rejected with `MALFORMED_FIELD`: leading `/`; any `\`; any `:` (drive letters and URI
  schemes); any empty segment (leading/trailing `/` or `//`); any `.` or `..` segment.
- The final filename suffix must be compatible with the asset `type`, compared ASCII
  case-insensitively:

| Type | Accepted extensions |
|---|---|
| `image` | `.png`, `.jpg`, `.jpeg` |
| `audio` | `.wav`, `.ogg` |
| `model` | `.gltf`, `.glb` |
| `material` | `.json` |
| `font` | `.ttf`, `.otf` |

A missing extension or a mismatched extension (for example `image` with `.gif`, or `audio`
with `.png`) is `MALFORMED_FIELD` on the `source` field.

## Parsing, unknown fields and strict mode

Validation order: JSON syntax -> root object -> unknown root fields -> `version` ->
`assets` array -> per asset: `id` (presence/type/format/duplicate), unknown asset fields,
`type`, `source` (path + extension). The parser returns the first error in that order.

Unknown object fields (root and asset entries) follow the scene format policy:

- Default lenient parsing (`parse_manifest`, or `parse_manifest_with(..., ParseOptions {})`)
  ignores unknown fields and returns them as `UNKNOWN_FIELD` warnings in
  `ParseOutcome.warnings`, with file, field path (`extra`, `assets[0].tags`) and asset
  context when the asset `id` is known.
- Strict parsing (`parse_manifest_strict`, or `parse_manifest_with` with
  `ParseOptions { strict: true }`) rejects the first unknown field with `UNKNOWN_FIELD`.
- Ignored fields are not kept in the model and are not re-serialized.

The JSON schema uses `additionalProperties: true` to match lenient parsing; strict
validation is provided by the loader.

## Deterministic serialization

`serialize_manifest(manifest)` output is byte-identical for the same manifest model:

- Compact JSON, no whitespace outside strings, no trailing newline.
- Root field order: `version`, `assets`.
- Assets are emitted sorted by ascending `id` using byte-wise `std.text.cmp`, regardless of
  their order in `manifest.assets` or the input file.
- Asset field order: `id`, `type`, `source`.
- Optional/unknown fields do not exist in v1 and are never emitted.

The output is accepted by the parser and by the JSON schema. `parse_manifest` preserves
input asset order, so `serialize_manifest(parse_manifest(serialize_manifest(m)))` equals
`serialize_manifest(m)`.

## Error model

All errors are `core.Error` values with a stable `core.ErrorCode`, a message, and context
populated where known:

- `file`: the `file` argument passed to the parse call (absent for registry validation of
  hand-built manifests).
- `field`: `version`, `assets`, `assets[0]`, `assets[0].id`, `assets[0].type`,
  `assets[0].source`, or the unknown field path.
- `asset`: the asset `id` once read and non-empty (`None` if the id is missing, malformed
  empty, or not a string).

| Code | When |
|---|---|
| `MALFORMED_JSON` | Input is not well-formed JSON (message includes parser diagnostic; field when reported). |
| `MISSING_FIELD` | Required field (`version`, `assets`, `id`, `type`, `source`) is absent. |
| `MALFORMED_FIELD` | Wrong JSON type, non-integer version, non-object root/asset, unknown asset type, invalid asset id, invalid source path, or extension/type mismatch. |
| `UNSUPPORTED_VERSION` | `version` is an integer other than `1`. |
| `DUPLICATE_ID` | Two assets share the same `id`; error points at the later entry (`assets[i].id`) with asset context. |
| `UNKNOWN_FIELD` | Warning (lenient) or error (strict) for an unknown root or asset field. |
| `ASSET_NOT_FOUND` | `AssetRegistry.resolve` asked for an id not present in the registry (`context.asset = Some(id)`). |

## Stable asset ID registry (`AssetRegistry`)

`AssetRegistry.from_manifest(manifest)` validates the manifest (same id/source/duplicate
rules as parsing; errors use `assets[i].id`/`assets[i].source` and asset context) and builds
a lookup table keyed only by logical `id`:

- `AssetRegistry.new()` — empty registry.
- `AssetRegistry.from_manifest(manifest)` — validates and builds; rejects duplicate ids
  with `DUPLICATE_ID`, invalid ids/source paths with `MALFORMED_FIELD`.
- `len()`, `is_empty()`, `contains(id)`.
- `resolve(id) -> AssetEntry` — returns a copy of the entry (`id`, `asset_type`, `source`);
  fails with `ASSET_NOT_FOUND`, `context.asset = Some(id)` and a suggestion when absent.
- `lookup(id) -> Option<AssetEntry>` — non-failing variant returning `None` when absent.
- `assets() -> [AssetEntry]` — read-only view sorted by ascending `id` (deterministic
  order, independent of manifest input order).

## Versioning and deferred work

Only manifest version `1` is accepted; any other version is rejected with
`UNSUPPORTED_VERSION` until a documented migration hook is added (ADR 0004).

Deferred: actual image/audio/glTF file loading and import metadata (BE-038/039), asset
dependency validation (BE-041), runtime resource cache/handles (BE-040), project.json
schema, file I/O and CLI wiring.

## Public API summary (`namespace assets`)

- Data model: `FORMAT_VERSION`, `MAX_ASSET_ID_LEN`, `MAX_SOURCE_PATH_LEN`, `AssetType`
  (`as_str`, `parse`, `extensions`, `accepts_extension`), `AssetEntry` (`new`),
  `AssetManifest` (`new`), `ParseOptions`, `ParseOutcome`.
- Parse/validate: `parse_manifest_with(text, file, options)`, `parse_manifest(text, file)`,
  `parse_manifest_strict(text, file)`.
- Serialize: `serialize_manifest(manifest) -> str`.
- Registry: `AssetRegistry` (`new`, `from_manifest`, `len`, `is_empty`, `contains`,
  `lookup`, `resolve`, `assets`).

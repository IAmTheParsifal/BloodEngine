# Scene JSON format (v1)

Scene files are versioned JSON documents (ADR 0004). The format is owned by `engine/scene`
and described mechanically by `schemas/scene.schema.json` (JSON Schema draft 2020-12).
This document defines the validation, compatibility and determinism rules enforced by the
loader and serializer.

## Example

```json
{
  "version": 1,
  "name": "MainScene",
  "entities": [
    {
      "id": "player",
      "name": "Player",
      "components": {
        "Transform": {
          "translation": [1.5, 2.0, -3.0],
          "rotation": [0.0, 0.0, 0.0, 1.0],
          "scale": [2.0, 2.0, 2.0]
        },
        "Sprite": { "asset": "player_texture" }
      }
    },
    {
      "id": "child",
      "parent": "player",
      "components": {}
    }
  ]
}
```

Parsing this document and calling `scene.serialize_scene` produces the canonical compact
form (field order fixed, entities sorted by id, optional fields omitted):

```json
{"version":1,"name":"MainScene","entities":[{"id":"child","parent":"player","components":{}},{"id":"player","name":"Player","components":{"Transform":{"translation":[1.5,2.0,-3.0],"rotation":[0.0,0.0,0.0,1.0],"scale":[2.0,2.0,2.0]},"Sprite":{"asset":"player_texture"}}}]}
```

## Fields

| Field | Required | Notes |
|---|---|---|
| `version` | yes | Integer; only `1` is supported. |
| `name` | yes | String scene display name. |
| `entities` | yes | Array of entity objects; may be empty. |
| entity `id` | yes | Non-empty string, unique within the scene. Stable scene-local identity; entity order in the array is preserved by parsing. |
| entity `name` | no | String display name. |
| entity `parent` | no | Non-empty id of another entity in the same scene. Forward references are allowed; unknown targets fail with `INVALID_PARENT`; self/indirect cycles fail with `CYCLE_DETECTED`. |
| entity `components` | yes | Object, may be empty. Component type names are object keys. |
| `Transform` | no | Object with optional `translation` (3 numbers), `rotation` (4 numbers, `[x,y,z,w]`), `scale` (3 numbers). Missing fields default to identity: `[0,0,0]`, `[0,0,0,1]`, `[1,1,1]`. Numbers must be finite `f32` values. `rotation` must be non-zero and is normalized on load. |
| `Sprite` | no | Object with required non-empty string `asset` (a stable logical asset ID, never a source path). |

Duplicate component keys in the same `components` object (`"Transform"` twice) are rejected
with `MALFORMED_FIELD`; unknown component names are governed by the policy below.

## Deterministic serialization

`scene.serialize_scene(scene)` is byte-identical for the same scene model:

- Compact JSON, no whitespace outside strings, no trailing newline.
- Root field order: `version`, `name`, `entities`.
- Entities are emitted sorted by ascending `id` using byte-wise `std.text.cmp`, regardless of
  their order in `scene.entities` or in the input file.
- Entity field order: `id`, `name` (only if present), `parent` (only if present), `components`.
- Component order within `components`: `Transform`, then `Sprite` (absent components omitted).
- `Transform` field order: `translation`, `rotation`, `scale`; `Sprite` field order: `asset`.
- Numbers are formatted by `std.json.Writer` `f32` formatting; rotation is stored normalized,
  so equivalent input rotations canonicalize to the same bytes.

## Unknown fields and components (compatibility policy)

Default parsing is lenient for forward compatibility:

- Unknown object fields (root, entity, `Transform`, `Sprite`) are ignored and recorded as
  warnings (`UNKNOWN_FIELD`) with file + field path (+ entity/component when known).
- Unknown component type names are ignored and recorded as warnings (`UNKNOWN_COMPONENT`)
  with file + field path + entity + component context.
- Ignored unknown fields/components are not kept in the model and are not re-serialized.

Strict parsing (`ParseOptions { strict: true }`, `parse_scene_strict`, or any `_with` API
given strict options) rejects the first unknown field with `UNKNOWN_FIELD` or unknown
component with `UNKNOWN_COMPONENT`, naming its location. The JSON schema uses
`additionalProperties: true` to match lenient parsing; strict validation is provided by the
loader.

New component types follow the same rule: add the component to `schemas/scene.schema.json`,
the scene model/loader, and this document. Older readers warn and ignore it (or reject it
in strict mode) instead of corrupting known data.

## Versioning and migration

Only format version `1` is accepted. A missing version is `MISSING_FIELD`; a non-number,
non-integer or out-of-range version is `MALFORMED_FIELD`; any other valid integer version is
rejected with `UNSUPPORTED_VERSION` and field `version`. When a future format version is
introduced, a documented migration hook must be added before accepting it (ADR 0004).

## Validation errors

All scene errors are `core.Error` values with a stable `core.ErrorCode`, a message, and
context populated where known:

- `file`: the `file` argument passed to the parse/load call (set for all parse/load errors;
  errors raised by `instantiate(scene)` on a hand-built model carry no file context).
- `field`: dotted path, e.g. `version`, `entities[0].id`,
  `entities[0].components.Transform.translation`, `entities[1].parent`.
- `entity`: entity id once `id` has been read and is non-empty.
- `component`: `Transform` or `Sprite` (or the unknown component name for warnings).

| Code | When |
|---|---|
| `MALFORMED_JSON` | Input is not well-formed JSON (message includes the parser diagnostic; field set when the parser reports one). |
| `MISSING_FIELD` | Required root/entity/component field (`version`, `name`, `entities`, `id`, `components`, `Sprite.asset`) is absent. |
| `MALFORMED_FIELD` | Wrong JSON type, wrong array length or non-number/out-of-range element, empty required string, non-object root/entity/component, zero rotation quaternion, duplicate component key. |
| `UNSUPPORTED_VERSION` | `version` is an integer other than `1`. |
| `DUPLICATE_ID` | Two entities share the same `id` (context points at the later entity). |
| `INVALID_PARENT` | `parent` references an id not present in the scene. |
| `CYCLE_DETECTED` | An entity is its own parent or part of a parent cycle. |
| `UNKNOWN_FIELD` | Warning (lenient) or error (strict) for an unknown object field. |
| `UNKNOWN_COMPONENT` | Warning (lenient) or error (strict) for an unknown component name. |
| `NOT_FOUND` | `SceneInstance.world_transform` asked for an id not in the instance. |

The parser returns the first error in validation order and never mutates caller state.

## ECS instantiation and atomic loads

`scene.instantiate(scene)` validates the model (non-empty unique ids, existing parents, no
cycles) and builds a fresh `SceneInstance`:

- One `ecs.Entity` per scene entity, created in scene model order so entity ids map
  deterministically to slot indices.
- Every entity gets a local `math.Transform` in `SparseSet<math.Transform>`; an entity with
  no `Transform` component receives the identity transform.
- `parent` links are installed in `TransformHierarchy`; `SceneInstance.world_transform(id)`
  composes parent transforms.
- `Sprite` data currently remains in the `Scene` data model only; it is not yet stored in
  ECS runtime state (deferred until runtime sprite storage exists). It round-trips through
  the scene model and JSON unchanged.

`scene.load_scene_into(text, file, mut target)` and
`scene.load_scene_into_with(text, file, options, mut target)` parse, validate and build a
complete replacement `SceneInstance` before swapping it into `target`. Any parse or
validation failure leaves `target` untouched (atomic load).

## Public API summary (`namespace scene`)

- Data model: `Scene`, `SceneEntity`, `Sprite`, `FORMAT_VERSION`, `ParseOptions`,
  `ParseOutcome`.
- Parse/validate: `parse_scene_with(text, file, options)` (returns scene + warnings),
  `parse_scene(text, file)` (lenient, warnings dropped), `parse_scene_strict(text, file)`.
- Serialize: `serialize_scene(scene) -> str`.
- ECS: `instantiate(scene) -> SceneInstance`, `SceneInstance.new()`,
  `SceneInstance.entity_for(id)`, `SceneInstance.world_transform(id)`,
  `load_scene_into(...)`, `load_scene_into_with(...)`.

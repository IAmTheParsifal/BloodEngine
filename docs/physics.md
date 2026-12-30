# Physics query primitives

Pure-logic geometric queries live in two Blood packages:

| Package | Location | Namespace | Purpose |
|---|---|---|---|
| `physics2d` | `engine/physics/2d` | `physics2d` | 2D AABB/circle overlap, ray vs AABB/circle, nearest-hit fold, spatial-grid broadphase |
| `physics3d` | `engine/physics/3d` | `physics3d` | 3D AABB/sphere overlap, AABB/sphere overlap, ray vs AABB/sphere, nearest-hit fold |

Both packages depend only on `math` (`math.Vec2`, `math.Vec3`, `math.TOLERANCE`). They contain
no platform, renderer, ECS or scene code and run on the Blood VM.

## Coordinates and units (ADR 0004)

- **2D:** XY plane, +X right, +Y up; 2D camera looks along -Z.
- **3D:** right-handed, +X right, +Y up, camera looks along -Z. 1 world unit = 1 meter.
- All vectors and distances are `f32`; ray distances are world units.

## Shapes

Constructors keep `min <= max` componentwise and normalize inverted corners and negative
half-extents to their magnitude.

- `physics2d.Aabb2 { min, max }`: `Aabb2.from_min_max`, `Aabb2.from_center_half_extents`.
- `physics2d.Circle2 { center, radius }`: `Circle2.new`.
- `physics3d.Aabb3 { min, max }`: `Aabb3.from_min_max`, `Aabb3.from_center_half_extents`.
- `physics3d.Sphere3 { center, radius }`: `Sphere3.new`.

Zero-extent AABBs (point, line, plane) are valid for overlap and raycasts. Floating-point
NaN in a constructor corner is ignored by `std.f32.min`/`max`, so constructors sanitize NaN
rather than preserving it; callers needing non-finite rejection tests must construct the
struct fields directly.

## Overlap

Overlap functions treat shapes as **closed sets**: touching edges, faces, corners or tangent
circles/spheres count as overlap.

- `physics2d.overlap_aabb2(a, b) -> bool`
- `physics2d.overlap_circle2(a, b) -> bool`
- `physics3d.overlap_aabb3(a, b) -> bool`
- `physics3d.overlap_sphere3(a, b) -> bool`
- `physics3d.overlap_aabb_sphere3(box, sphere) -> bool` (closest point on box to sphere center)

Circles/spheres with radius `0` behave as points. A negative radius is invalid and never
overlaps (returns `false`).

## Ray semantics

Types: `physics2d.Ray2` / `physics2d.RayHit2` and `physics3d.Ray3` / `physics3d.RayHit3`.
`Ray* { origin, direction }`; `RayHit* { distance, point, normal }`.

Functions:

- `physics2d.raycast_aabb2(ray, box, max_distance) -> Option<RayHit2>`
- `physics2d.raycast_circle2(ray, circle, max_distance) -> Option<RayHit2>`
- `physics3d.raycast_aabb3(ray, box, max_distance) -> Option<RayHit3>`
- `physics3d.raycast_sphere3(ray, sphere, max_distance) -> Option<RayHit3>`

Rules:

- `direction` need not be unit length; queries normalize it internally. `distance` is in
  world units along the normalized direction, so scaling the input direction does not change
  the hit.
- A zero-length or non-finite direction, non-finite origin/shape inputs, or a non-finite
  `max_distance` returns `None`.
- `max_distance` is an inclusive cutoff: hits require `0 <= distance <= max_distance`.
  A negative `max_distance` returns `None`; `max_distance == 0` permits only a distance-0
  boundary hit.
- A ray starting outside returns the first entry surface hit with the outward unit face
  normal (AABB) or radial normal (circle/sphere). A ray starting inside or on the boundary
  returns the first forward exit surface hit (distance `0` when leaving directly from the
  surface); the exit normal points outward. This intentionally ignores the convention that
  some engines use to report inside-origin rays as misses or back-face hits.
- AABB slab ties on an exact edge/corner pick the face normal deterministically in axis
  order x, then y, then z.
- Circle/sphere raycasts require `radius > 0` and finite radius; radius `<= 0` returns
  `None`. A zero discriminant (exact tangent) is a valid hit. A discriminant within
  `math.TOLERANCE` below zero is clamped to zero and treated as a tangent hit.
- `raycast_circle2`/`raycast_sphere3` use the quadratic discriminant; solve stability is
  adequate for `f32` query distances in this slice, not a general continuous-collision
  solver.

### Nearest-hit fold

`physics2d.nearest_hit2(a, b)` and `physics3d.nearest_hit3(a, b)` fold two `Option` hits
deterministically: `None` is ignored, hits with negative or non-finite distance are ignored,
the smallest non-negative distance wins, and `a` is kept on an exact distance tie. Use it to
reduce multiple shape hits to one nearest hit without allocating a list.

## 2D broadphase (spatial grid)

`physics2d.SpatialGrid2` is a deterministic, pure-logic spatial-grid broadphase keyed by
caller-provided stable `u64` ids (no ECS dependency). It has no global state.

API:

- `SpatialGrid2.new(cell_size: f32) -> Option<SpatialGrid2>`: returns `None` unless
  `cell_size` is finite and `> 0`.
- `insert(id, aabb) -> bool`: inserts a new id; returns `false` (grid unchanged) for an
  invalid AABB or an id already present (duplicate inserts are rejected, not upserted).
- `update(id, aabb) -> bool`: replaces an existing id's AABB and moves its cells; returns
  `false` (grid unchanged) for an invalid AABB or unknown id.
- `remove(id) -> bool`: removes an existing id; `false` if absent.
- `contains(id) -> bool`, `len() -> u64`, `clear()`.
- `candidate_pairs() -> Vec<BroadphasePair2>`: unique unordered pairs normalized to
  `a < b` (`BroadphasePair2 { a, b }`), sorted ascending by `(a, b)`.
- `query_aabb(query) -> Vec<u64>`: sorted unique candidate ids (superset of objects whose
  AABBs overlap `query` under `overlap_aabb2`; callers narrow-test).

Cell and large-object rules:

- AABB coverage uses closed extents: both `min` and `max` map to
  `floor(coord / cell_size)` per axis. Boxes touching on a cell boundary share a cell, and
  negative coordinates use floor (`-0.5 / 1.0 -> cell -1`). Zero-extent AABBs (points,
  lines) use the same rule (a point occupies one cell) and remain candidates for
  overlapping boxes.
- An object occupying more than `MAX_CELLS_PER_OBJECT` (`256`) cells, or whose cell
  coordinates exceed the internal ±1e15 clamp (extreme finite world coordinates), becomes
  a **large object**. Large objects are always paired with every other object and always
  returned by `query_aabb`, so no true overlap can be dropped. A query AABB that is itself
  large returns every object id.
- Inputs are validated: non-finite or inverted (`min > max`) AABBs are rejected by
  `insert`/`update` and make `query_aabb` return an empty list. `Aabb2` constructors
  normalize inverted corners; direct struct literals are rejected if inverted.
- Candidate pairs are a superset of true `overlap_aabb2` overlaps: objects sharing a cell
  are paired even if their AABBs do not overlap (false positives are narrowed by the
  caller). Output ordering is deterministic and independent of insertion order.

Invariants (covered by VM tests in `broadphase_tests.blood`):

- Zero false negatives: every pair with `overlap_aabb2(a, b)` appears in
  `candidate_pairs()`.
- No duplicate pairs; pairs strictly normalized and lexicographically sorted; query ids
  strictly sorted and unique.
- Candidate count never exceeds all `n*(n-1)/2` pairs and is strictly smaller on
  spread-out deterministic data (LCG-generated, fixed seed).
- `insert`/`update`/`remove`/`clear` keep results consistent with a reference model;
  moving or removing boxes leaves no stale cell entries.

Current limits: single-threaded, no pair caching, memory proportional to occupied cells,
and a simple grid tradeoff between dense clusters and cell count. Large objects degrade
toward brute force by design. The cell count limit, extreme coordinate clamp, and
closed-extent boundary policy are documented constants/behavior; callers must narrow-test
candidate pairs and query results with `overlap_aabb2`.

## Tolerances

Tests and tangent checks use `math.TOLERANCE` (`1e-5` `f32`) via `math.approx_eq` /
`Vec2.approx_eq` / `Vec3.approx_eq`. Overlap and raycast code itself does not snap generic
coordinates to a tolerance except for the circle/sphere discriminant tangent clamp.

## Implemented

- 2D and 3D AABB/circle/sphere value types with normalizing constructors.
- Closed-set AABB/AABB, circle/circle, sphere/sphere, and AABB/sphere overlap.
- Ray vs AABB slab raycasts (2D/3D) and ray vs circle/sphere raycasts (2D/3D) with unit
  distance, hit point, outward normal, inclusive `max_distance`, deterministic edge ties,
  inside-origin exit semantics, and non-finite input rejection.
- Deterministic `nearest_hit2` / `nearest_hit3` fold helpers.
- 2D deterministic spatial-grid broadphase (`SpatialGrid2`) with large-object fallback,
  candidate pair and AABB query APIs.
- VM-run tests in `engine/physics/2d/physics2d_tests.blood`,
  `engine/physics/2d/broadphase_tests.blood`, and
  `engine/physics/3d/physics3d_tests.blood`.

## Deferred

Not part of this pure-logic slice (tracked in `IMPLEMENTATION_PLAN.md`):

- Collision response, resolution, impulse/friction and dynamic bodies.
- Triggers, sensors, collision layers/masks and contact events.
- 3D broadphase and advanced broadphases (BVH/SAP); spatial queries beyond the 2D grid's
  candidate-pair/AABB query surface.
- ECS adapters, collider components, system scheduling and fixed-step physics integration.
- Continuous collision detection, capsules/convex/mesh shapes, and sweeps.
- Native compilation and renderer/platform integration (blocked by the missing native
  toolchain and SDL3 on this milestone; see `docs/setup.md`).

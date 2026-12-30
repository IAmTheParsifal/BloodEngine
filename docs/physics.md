# Physics query primitives

Pure-logic geometric queries live in two Blood packages:

| Package | Location | Namespace | Purpose |
|---|---|---|---|
| `physics2d` | `engine/physics/2d` | `physics2d` | 2D AABB/circle overlap, ray vs AABB/circle, nearest-hit fold |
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
- VM-run tests in `engine/physics/2d/physics2d_tests.blood` and
  `engine/physics/3d/physics3d_tests.blood`.

## Deferred

Not part of this pure-logic slice (tracked in `IMPLEMENTATION_PLAN.md`):

- Collision response, resolution, impulse/friction and dynamic bodies.
- Triggers, sensors, collision layers/masks and contact events.
- Broadphase (SAP/BVH/grid) and spatial queries beyond point/ray overlap.
- ECS adapters, collider components, system scheduling and fixed-step physics integration.
- Continuous collision detection, capsules/convex/mesh shapes, and sweeps.
- Native compilation and renderer/platform integration (blocked by the missing native
  toolchain and SDL3 on this milestone; see `docs/setup.md`).

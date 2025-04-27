Causes the weapon to fire additional bullets per shot at offsets.

# Fields

### Offsets

(x, y) offsets in degrees to fire the additional bullets at. One bullet is fired per pair. x specifies the yaw (positive = right), y specifies the pitch (positive = up).

- Type: List[float] | List[List[float]]
  - Accepts [x1, y1, x2, y2, ...] | [[x1, y1], [x2, y2], ...]
- Default: []

### AimOffsetMod

Modifier applied to offsets when aiming down sights.

- Alt. Names: AimMod
- Type: float
- Default: 1

### Repeat

Number of times to repeat the offsets, increasing by a factor each time. For instance, offset (2,1) repeats to (4,2), (6,3), ...

- Alt. Names: Repeats
- Type: int
- Default: 0

### UseAimDir

Offsets fire from the center of view rather than using the original shot's spread. Always enabled on shotguns.
- Alt. Names: IgnoreSpread
- Type: bool
- Default: false

### Spread

Specifies the spread to apply to each bullet (in addition to shotgun cone size). If less than 0, uses the weapon's spread.
- Type: float
- Default: 0

### IgnoreSpreadMod

Ignores spread modifiers applied to Offset, Spread, and shotgun cone size.
- Type: bool
- Default: false

### CancelShot

Cancels the shot that the gun would normally fire.

- Alt. Names: CancelNormalShot
- Type: bool
- Default: false

### ForceSingleBullet

Only applies to shotguns. Fires a single bullet at offsets rather than a whole shotgun blast.

- Alt. Names: SingleBullet
- Type: bool
- Default: false

### RunHitTriggers

Enables running hit triggers (e.g. Hit, BulletLanded) and miss triggers from bullets fired by this.
- Alt. Names: HitTriggers
- Type: bool
- Default: true
When the trigger condition occurs, fires additional bullets at offsets.

# Fields

### Offsets

(x, y) offsets in degrees to fire the additional bullets at. One bullet is fired per pair. x specifies the yaw (positive = right), y specifies the pitch (positive = up).

- Type: List[float] | List[List[float]]
  - Accepts [x1, y1, x2, y2, ...] | [[x1, y1], [x2, y2], ...]
- Default: []

### Repeat

Number of times to repeat the offsets, increasing by a factor each time. For instance, offset (2,1) repeats to (4,2), (6,3), ...

- Alt. Names: Repeats
- Type: int
- Default: 0

### ApplySpreadPerShot

Applies weapon spread to each individual bullet. Shotgun cone size is always applied.

- Alt. Names: ApplySpread
- Type: bool
- Default: false

### ForceSingleBullet

Only applies to shotguns. Fires a single bullet at offsets rather than a whole shotgun blast.

- Alt. Names: SingleBullet
- Type: bool
- Default: false

### FireFrom

Determines where the shot fires from.
- Default: User
- Accepted Types:
  - User: Fires from the player.
  - HitPos: Fires from where the bullet landed, in the direction of the original shot.
  - HitNormal: Fires from where the bullet landed, in the direction of the surface's normal. Must be paired with a positional hit trigger (e.g. BulletLanded, Hit).
  - HitReflect: Fires from where the bullet landed, in the direction of the original shot reflected across the surface's normal (like ricochet). Must be paired with a positional hit trigger (e.g. BulletLanded, Hit).

### HitTriggerTarget

Only usable with FireFromHitPos. When spawned on a hit, shots can hit the target they were fired from.
- Type: bool
- Default: false

### RunHitTriggers

Enables running hit triggers (e.g. Hit, BulletLanded) from bullets fired by this.
- Alt. Names: HitTriggers
- Type: bool
- Default: true

### Trigger

The trigger for this effect.

- Alt. Names: TriggerType
- Type: Trigger
- Default: Invalid
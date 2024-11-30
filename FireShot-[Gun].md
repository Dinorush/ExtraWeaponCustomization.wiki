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

### FireFromHitPos

Only usable with positional triggers. Fires the shots from the position that they landed on rather than the user.
- Type: bool
- Default: false
- Positional Triggers: BulletLanded, Hit, Damage, Charge, Kill

### HitTriggerTarget

Only usable with FireFromHitPos. When spawned on a hit, shots can hit the target they were fired from.
- Type: bool
- Default: false

### Trigger

The trigger for this effect.

- Alt. Names: TriggerType
- Type: Trigger
- Default: Invalid
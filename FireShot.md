When the trigger condition occurs, fires additional bullets at offsets. When using a Hit FireFrom setting, uses the shot modifiers from the original shot.

# Fields

### Offsets

(x, y) offsets in degrees to fire the additional bullets at. One bullet is fired per pair. x specifies the yaw (positive = right), y specifies the pitch (positive = up).

- Type: List[float] | List[List[float]]
  - Accepts [x1, y1, x2, y2, ...] | [[x1, y1], [x2, y2], ...]
- Default: []

### ArchetypeID

The archetype to pull damage-related stats from. If 0, pulls from the weapon's archetype instead.
- Alt. Names: Archetype, ArchID, Arch
- Type: int
- Default: 0

### Repeat

Number of times to repeat the offsets, increasing by a factor each time. For instance, offset (2,1) repeats to (4,2), (6,3), ...

- Alt. Names: Repeats
- Type: int
- Default: 0

### Spread

Specifies the spread to apply to each bullet (in addition to shotgun cone size). If less than 0, uses the weapon's spread.
- Type: float
- Default: 0

### IgnoreSpreadMod

Ignores spread modifiers applied to Offset, Spread, and shotgun cone size.
- Type: bool
- Default: false

### UseParentShotMod

Uses the parent shot's modifiers and group modifiers. Otherwise, copies them into new objects instead.
- Alt. Names: ParentShotMod
- Type: bool
- Default: true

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
  - HitPos: Fires from where the bullet landed, in the direction of the original shot. Must be paired with a positional hit trigger.
  - HitNormal: Fires from where the bullet landed, in the direction of the surface's normal. Must be paired with a positional hit trigger. 
  - HitReflect: Fires from where the bullet landed, in the direction of the original shot reflected across the surface's normal (like ricochet). Must be paired with a positional hit trigger.
    - Positional triggers: BulletLanded, Prehit, Hit, Damage, Kill

### UserUseAimDir

When FireFrom is set to User, fires from the center of view rather than the original shot. This has undefined behavior when not paired with Hit or Fire triggers that have no delay.
- Alt. Names: UseAimDir
- Type: bool
- Default: true

### DamageFriendly

Allows bullets fired to damage teammates. Does not apply if Projectile also exists.
- Alt. Names: FriendlyFire
- Type: bool
- Default: true

### DamageOwner

Allows bullets fired to damage the user. Does not apply if Projectile also exists.
- Alt. Names: DamageUser
- Type: bool
- Default: true

### HitTriggerTarget

Only usable with FireFromHitPos. When spawned on a hit, shots can hit the target they were fired from.
- Type: bool
- Default: false

### RunHitTriggers

Enables running hit triggers (e.g. Hit, BulletLanded) and miss triggers from bullets fired by this.
- Alt. Names: HitTriggers
- Type: bool
- Default: true

### Trigger

The trigger for this effect.

- Alt. Names: TriggerType
- Type: Trigger
- Default: Invalid
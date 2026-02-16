Causes bullets to fire additional bullets from where they land. These bullets fire in a dome from the surface they landed on or a sphere if they hit an enemy/player/lock. Active bullet modifiers do not apply (Projectile, Thick Bullet, Wall Pierce) and they use the Shrapnel damage type. Backstab bonus is dependent on the user's position relative to hit locations. The damage falloff of the original hit is also applied.

# Fields

### Count

The number of bullets to fire.
- Type: int
- Default: 0

### ArchetypeID

Optional (ignored if 0). The archetype to pull damage-related stats from. Overrides Damage, DamageFalloff, PrecisionDamageMulti, StaggerDamageMulti, and PierceLimit if used.
- Alt. Names: Archetype, ArchID, Arch
- Type: int
- Default: 0

### MaxRange

The maximum distance bullets can fly. Does not apply if using Projectile.
- Alt. Names: Range
- Type: float
- Default: 0

### MaxAngle

The maximum angle bullets can spread. Ignored when originating from an enemy hit, unless using FireFrom set to HitPos.
- Alt. Names: Angle
- Type: float
- Default: 180

### Damage

The damage each bullet deals.
- Type: float
- Default: 0

### DamageFalloff

The damage falloff of the bullets. Uses a similar calculation as normal shots (100% damage at x, linearly falling to 10% damage at y).
- Type: Vector2
- Default: `{ "x": 100, "y": 100 }`

### PrecisionDamageMulti

The precision multiplier when damaging a weakspot. Cannot deal less than non-weakspot damage.
- Alt. Names: PrecisionMulti, PrecisionMult, Precision
- Type: float
- Default: 1

### StaggerDamageMulti

The stagger multiplier. If set to 0, will not flinch enemies.
- Alt. Names: StaggerMulti, StaggerMult, Stagger
- Type: float
- Default: 1

### FriendlyDamageMulti

Additional multiplier on friendly fire, multiplied with the PlayerDataBlock modifier.
- Alt. Names: FriendlyMulti, FriendlyMult
- Type: float
- Default: 1

### PierceLimit

The amount of enemies each bullet can hit.
- Alt. Names: PiercingDamageCountLimit, Pierce
- Type: int
- Default: 1

### FireFrom

How the shrapnel is fired if occurring from a wall.
- Accepted Types:
  - HitPos: Bullets fire in the direction of the triggering shot.
  - HitNormal (Default): Bullets fire perpendicular to the surface.
  - HitReflect: Bullets fire using a "bounce" trajectory off the surface.

### WallHandling

How the shrapnel interacts with nearby walls. Accepts the following values
- None: Bullets keep their random trajectories regardless of nearby walls.
- Avoid (default): If a bullet would hit a wall within WallHandlingDist, it fires in the opposite direction instead.
- Ricochet: If a bullet would hit a wall within WallHandlingDist, it fires to the wall and then bounces off it. Each segment hits up to PierceLimit separately. If Projectile is used, it should use its own ricochet property instead.

### WallHandlingDist

The distance in meters within which a wall is considered nearby for WallHandling.
- Alt. Names: WallDist
- Type: float
- Default: 1

### IgnoreFalloff

Ignores damage falloff from the originating shot (but not this shrapnel's DamageFalloff) when calculating damage.
- Type: bool
- Default: false

### DamageLimb

Damages the limb that the shrapnel hit. If disabled, the damage dealt is still affected by armor and weakspot multipliers.
- Type: bool
- Default: false

### IgnoreArmor

Ignores armor when calculating damage dealt.
- Type: bool
- Default: false

### IgnoreBackstab

Ignores backstab bonus when calculating damage dealt.
- Alt. Names: IgnoreBackDamage, IgnoreBackBonus
- Type: bool
- Default: false

### IgnoreShotMods

Ignores shot modifiers when calculating damage dealt.
- Alt. Names: IgnoreShotMod
- Type: bool
- Default: false

### UseParentShotMod

Uses the parent shot's modifiers and group modifiers. Otherwise, copies them into new objects instead.
- Alt. Names: ParentShotMod
- Type: bool
- Default: true

### DamageFriendly

Allows shrapnel to damage teammates.
- Alt. Names: FriendlyFire
- Type: bool
- Default: true

### DamageOwner

Allows shrapnel to damage the user.
- Alt. Names: DamageUser
- Type: bool
- Default: true

### DamageLocks

Allows shrapnel to damage locks.
- Type: bool
- Default: true

### Traits

Bullet-modifying traits to apply to the shrapnel. Only allows Projectile, Thick Bullet, and Wall Pierce.
- Type: List[Property]
- Default: []

### HitTriggerTarget

When spawned from a hit trigger, shrapnel can hit the target they were fired from.
- Type: bool
- Default: false

### RunHitTriggers

Enables running hit triggers (e.g. Hit, ShrapnelLanded) and miss triggers from bullets fired by this.
- Alt. Names: HitTriggers
- Type: bool
- Default: true

### ApplyAttackCooldown
Causes enemies to suffer damage taken cooldowns on their abilities. This prevents them from using non-tank tongues and cancels shooter barrages.
- Alt. Names: ApplyAttackCooldowns
- Type: bool
- Default: true

### ApplyPositionMode

Determines where the effect occurs when using positional triggers. Otherwise, it occurs at the user's position.
- Accepted Values:
  - Relative (Default): Trigger location remains relative to the object or enemy that was hit.
  - Absolute: Trigger location remains exactly where the hit occurred.
  - User: Trigger location occurs at the user's position.

### Trigger

The trigger condition for this effect. If the trigger does not occur on a specific position/entity, the shrapnel is created on the user. Cannot use Shrapnel-type triggers unless explicitly specified - it is the developer's responsibility to avoid infinite loops!
- Alt. Names: TriggerType
- Type: Trigger
  - Positional Activate Triggers: BulletLanded, ChargeLanded, Prehit, Hit, Damage, Charge, Kill
- Default: BulletLanded
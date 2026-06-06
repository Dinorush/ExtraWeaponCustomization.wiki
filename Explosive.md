Causes bullets to create explosions where they land. Explosions damage the nearest limb to their position and are affected by its weakspot and armor multipliers. Backstab bonus is dependent on the user's aim angle like bullets, not explosion position. The damage falloff of the original hit is also applied. *Note*: On host direct hits, explosion damage is applied before direct damage.

# Fields

### MaxDamage

The maximum damage dealt.
- Type: float
- Default: 0

### MinDamage

The minimum damage dealt.
- Type: float
- Default: 0

### InnerRadius

The radius from the explosion within which maximum damage is dealt. Must be smaller than or equal to Radius.
- Alt. Names: MinRadius
- Type: float
- Default: 0

### Radius

The maximum radius from the explosion within which damage is dealt.
- Alt. Names: MaxRadius
- Type: float
- Default: 0

### FriendlyInnerRadius

The radius from the explosion within which maximum damage is dealt to players. Must be smaller than or equal to FriendlyRadius. Uses InnerRadius if FriendlyRadius is 0 or less.
- Alt. Names: FriendlyMinRadius
- Type: float
- Default: 0

### FriendlyRadius

The maximum radius from the explosion within which damage is dealt to players. Uses Radius if 0 or less.
- Alt. Names: FriendlyMaxRadius
- Type: float
- Default: 0

### Exponent

The exponent used in damage calculations. Higher exponents cause damage to drop off sooner.
- Type: float
- Default: 1

### PrecisionDamageMulti

The precision multiplier when damaging a weakspot. Cannot deal less than non-weakspot damage.
- Alt. Names: PrecisionMulti, PrecisionMult, Precision
- Type: float
- Default: 0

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

### IgnoreFalloff

Ignores damage falloff (from the original hit, not explosion falloff) when calculating damage.
- Type: bool
- Default: false

### DamageLimb

Damages the limb that the explosion hit. If disabled, the damage dealt is still affected by armor and weakspot multipliers.
- Type: bool
- Default: true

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

Allows explosions to damage teammates.
- Alt. Names: FriendlyFire
- Type: bool
- Default: true

### DamageOwner

Allows explosions to damage the user.
- Alt. Names: DamageUser
- Type: bool
- Default: true

### DamageLocks

Allows explosions to damage locks.
- Type: bool
- Default: true

### HitFromExplosionPos

Changes hit direction to use the target's position relative to the explosion, rather than the original firing direction.
- Alt. Names: HitFromExplosionPosition
- Type: bool
- Default: false

### HitClosestFirst

Hits enemies in order of ascending distance. Useful if the order of hits matters for other properties.
- Alt. Names: ClosestFirst
- Type: bool
- Default: false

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

The trigger condition for this effect. If the trigger does not occur on a specific position/entity, the explosion is created on the user. Cannot use Explosive-type triggers unless explicitly specified - it is the developer's responsibility to avoid infinite loops!
- Alt. Names: TriggerType
- Type: Trigger
  - Positional Triggers: BulletLanded, ChargeLanded, Kill, [Hit Triggers](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger#hit-triggers)
- Default: BulletLanded

### SoundID

The ID or name of the sound to play.

- Alt. Names: Sound
- Type: uint | string
- Default: 704948356 (Mine explosion)

### EnableMineFX

Creates the tripmine explosion visual effect.
- Alt. Names: MineFX
- Type: bool
- Default: false

### GlowColor

The color used for the explosion FX.
- Alt. Names: Color
- Type: Color
- Default: #FF3300FF

### GlowIntensity

The intensity of the explosion FX.
- Alt. Names: Intensity
- Type: float
- Default: 5

### GlowDuration

The time in seconds that the explosion FX stays visible.
- Alt. Names: Duration
- Type: float
- Default: 0.1

### GlowFadeDuration

The time in seconds at the end of the explosion FX duration that it fades over. Fades linearly.
- Alt. Names: FadeDuration
- Type: float
- Default: 0.1

### ScreenShakeIntensity

Intensity of screen shake applied by this explosion.
- Alt. Names: ShakeIntensity
- Type: float
- Default: 0

### ScreenShakeFrequency

Frequency of the screen shake.
- Alt. Names: ShakeFrequency
- Type: float
- Default: 30

### ScreenShakeDuration

Time in seconds that the screen shake lasts.
- Alt. Names: ShakeDuration
- Type: float
- Default: 0

### ScreenShakeInnerRadius

Radius within which screen shake applies at full strength. Uses InnerRadius instead if 0. Shake strength scales between radii by Exponent.
- Alt. Names: ShakeInnerRadius
- Type: float
- Default: 0

### ScreenShakeRadius

Maximum radius within which screen shake applies. Uses Radius instead if 0. Shake strength scales between radii by Exponent.
- Alt. Names: ShakeRadius
- Type: float
- Default: 0
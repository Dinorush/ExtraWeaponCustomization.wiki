Upon hitting a target, applies a damage over time effect for a duration. These can stack, are affected by the damage falloff and backstab bonus of the original hit, and are affected by damage modifiers at the time of firing. The damage is affected by armor and weakspots and does not cause flinch (but can still stagger). If applied by an explosion, damage is affected by both damage falloff of the original shot and the explosion falloff. *Note*: The first damage tick does not occur instantly.

# Fields

### TotalDamage

The total damage to deal over the duration.
- Alt. Names: Damage
- Type: float
- Default: 0

### EndDamageFrac

The portion of damage to deal at the end of the duration. Specifically, the damage portion per tick is interpolated from 1 to this value.
- Alt. Names: DamageEndFrac
- Type: float
- Default: 1

### Exponent

The exponent used to interpolate damage dealt. Higher exponents interpolate more quickly at the beginning.
- Type: float
- Default: 1

### PrecisionDamageMulti

The precision multiplier of the effect when applied to a weakspot. Cannot deal less than non-weakspot damage.
- Alt. Names: PrecisionMulti, PrecisionMult, Precision
- Type: float
- Default: 0

### StaggerDamageMulti

The stagger multiplier of the effect.
- Alt. Names: StaggerMulti, StaggerMult, Stagger
- Type: float
- Default: 0

### FriendlyDamageMulti

Additional multiplier on friendly fire, multiplied with the PlayerDataBlock modifier.
- Alt. Names: FriendlyMulti, FriendlyMult
- Type: float
- Default: 1

### Duration

The length of time in seconds that the effect lasts. If Duration * TickRate is not a whole number, it is rounded down.
- Type: float
- Default: 0

### TickRate

The number of times damage is dealt per second.

- Alt. Names: HitRate
- Type: float
- Default: 2

### StackLimit

The maximum number of damage over time instances that can be applied to a single enemy. When exceeded, the oldest instance is replaced. Ignored if 0.
- Alt. Names: Limit
- Type: int
- Default: 0

### IgnoreFalloff

Ignores damage falloff when calculating damage dealt.

- Type: bool
- Default: false

### DamageLimb

Damages the limb that the effect was applied to. If disabled, the damage dealt is still affected by armor and weakspot multipliers from the limb it hit.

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

### CalcShotModsPerTick

Applies shot modifiers to each tick individually rather than at the time of firing.
- Alt. Names: CalcShotModPerTick
- Type: bool
- Default: false

### ApplyAttackCooldown

Causes enemies to suffer damage taken cooldowns on their abilities. This prevents them from using non-tank tongues and cancels shooter barrages.
- Alt. Names: ApplyAttackCooldowns
- Type: bool
- Default: false

### HitmarkerCooldown

The length of time in seconds before another hitmarker can be generated per target. Kill hitmarkers will always be shown. Ignored if 0 or less.
- Type: float
- Default: 0

### GlowColor

The color of the glow applied to enemies afflicted with a damage over time effect.
- Type: Color
- Default: #000000FF

### GlowIntensity

The intensity of the glow. Effect stacks increase this additively.
- Type: float
- Default: 1

### GlowRange

The radius of the glow.
- Type: float
- Default: 0

### Trigger

The trigger condition for this effect.  Cannot use DOT-type triggers unless explicitly specified - it is the developer's responsibility to avoid infinite loops!
- Alt. Names: TriggerType
- Type: Trigger
  - Requires [Hit Triggers](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger#hit-triggers)
- Default: Hit

### BatchStacks

Allows multiple damage over time stacks to group into the same instance. Always disabled if StackLimit is used. Disable if the number of damage over time hits needs to be accurate, e.g. for a damage over time hit trigger.
- Type: bool
- Default: true
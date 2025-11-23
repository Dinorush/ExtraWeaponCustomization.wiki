Applies foam where bullets/melee lands. Generated foam blobs cannot combine with other blobs. Foam amount and expansion speed are affected by damage falloff.

# Fields

### Amount

Amount of foam applied to enemies on direct hit triggers. Scales with weakspot and armor multipliers.
- Type: float
- Default: 0

### PrecisionAmountMulti

The precision multiplier for direct foam when hitting a weakspot. Cannot apply less than non-weakspot amount.
- Alt. Names: PrecisionMulti, PrecisionMult, Precision
- Type: float
- Default: 0

### IgnoreArmor

Ignores armor when calculating direct hit foam applied.
- Type: bool
- Default: false

### IgnoreBackstab

Ignores backstab multipliers when calculating direct hit foam applied.
- Type: bool
- Default: false

### IgnoreDamageMods

Ignores damage modifiers when calculating direct hit foam applied.
- Alt. Names: IgnoreDamageMod
- Type: bool
- Default: false

### BubbleAmount

The amount/volume of foam blob created where triggers occur. Still applies on direct hits to enemies (can stack with Amount). Obeys normal foam rules, i.e. unaffected by armor and weakspots. Default for most vanilla foam is 3.
- Alt. Names: Bubble
- Type: float
- Default: 0

### BubbleStrength

Modifier on the strength of foam created. Does not affect volume/size.
- Alt. Names: Strength
- Type: float
- Default: 1

### BubbleExpandSpeed

Amount/volume that foam blobs expand by per second, up to BubbleAmount.
- Alt. Names: ExpandSpeed
- Type: float
- Default: 0.3

### BubbleOnDoors

Allows bubbles to be applied to doors.
- Alt. Names: OnDoors
- Type: bool
- Default: true

### BubbleIgnoreModifiers

Bubbles ignore modifiers applied when hitting enemies (weakspot, armor, damage mods). When disabled, uses the same modifier settings as direct hit foam.
- Alt. Names: BubbleIgnoreMods
- Type: bool
- Default: true

### BubbleLifetime

The length of time in seconds that bubbles last. If 0 or less, bubbles live forever.
- Alt. Names: Lifetime
- Type: float
- Default: 0

### FoamTime

Specifies the time targets will be foamed for when foamed by this effect. If 0 or less, uses the target's natural foam time instead. If multiple sources with different foam times foam a target, they add foam time proportional to the foam amount applied.
- Alt. Names: Time
- Type: float
- Default: 0

### FoamTimeType

Determines how FoamTime interacts with the target's normal foam time.
- Alt. Names: TimeType
- Default: Min
- Accepted Types:
  - Min: Uses the minimum between FoamTime and the target's foam time.
  - Mult | Multiply: Multiplies the target's foam time by FoamTime.
  - Override: Uses FoamTime, ignoring the target's foam time.

### IgnoreFalloff

Ignores damage falloff for foam amount and expansion speed.
- Type: bool
- Default: false

### IgnoreBooster

Ignores Glue Strength booster modifiers on foam strength.
- Type: bool
- Default: true

### Trigger

The trigger for this effect. Cannot apply when hitting players or locks.

- Alt. Names: TriggerType
- Type: Trigger
  - Requires [Hit Triggers](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger#hit-triggers), BulletLanded, or ChargeLanded
- Default: BulletLanded
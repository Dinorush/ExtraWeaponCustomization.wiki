Applies foam where bullets/melee lands. Generated foam blobs cannot combine with other blobs. Foam amount and expansion speed are affected by damage falloff.

# Fields

### Amount

Amount of foam applied to enemies on direct hit triggers. Scales with weakspot and armor multipliers.
- Type: float
- Default: 0

### PrecisionAmountMulti

The precision multiplier when hitting a weakspot. Cannot apply less than non-weakspot amount.
- Alt. Names: PrecisionMulti, PrecisionMult, Precision
- Type: float
- Default: 0

### FoamTime

Specifies the time targets will be foamed for when foamed by this effect's direct hits. Ignored if 0 or less. Note: stable only for foam effects with the same values. Different foam effects (including bubbles) will override with their own logic!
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

### IgnoreArmor

Ignores armor when calculating direct hit foam applied.
- Type: bool
- Default: false

### IgnoreBackstab

Ignores backstab multipliers when calculating direct hit foam applied.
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

### IgnoreFalloff

Ignores damage falloff for foam amount and expansion speed.
- Type: bool
- Default: false

### Trigger

The trigger for this effect. Cannot apply when hitting players or locks.

- Alt. Names: TriggerType
- Type: Trigger
  - Valid Activate Triggers: BulletLanded, Prehit, Hit, Damage, Charge
- Default: BulletLanded
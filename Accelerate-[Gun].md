Modifies the fire rate or damage of the weapon with continuous fire. Burst weapons have burst delay reduced proportionally to fire rate increase.

# Fields

### EndShotDelay

Shared field with EndFireRate and EndFireRateMod (only use one). The shot delay to reach when acceleration is finished, applying a fire rate modifier equal to `[BaseShotDelay/EndShotDelay]`. It can be higher than the initial shot delay. Ignored if 0 or less.
- Alt. Names: AccelShotDelay
- Type: float
- Default: 0

### EndFireRate

Shared field with EndShotDelay and EndFireRateMod (only use one). The fire rate in shots per second to reach when acceleration is finished, applying a modifier equal to `[EndFireRate/BaseFireRate]`. It can be lower than the initial fire rate. Ignored if 0 or less.
- Alt. Names: AccelFireRate
- Type: float
- Default: 0

### EndFireRateMod

Shared field with EndShotDelay and EndFireRate (only use one). The modifier applied to fire rate when acceleration is finished.
- Alt. Names: AccelFireRateMod, FireRateMod
- Type: float
- Default: 1

### FireRateStackLayer

Determines how this effect stacks with other fire rate modifier effects.

- Alt. Names: FireRateLayer
- Type: StackType
- Default: Multiply

### EndShotMod

The shot modifier to reach when acceleration is finished.
- Alt. Names: AccelShotMod, ShotMod
- Type: float
- Default: 1

### ModStatType

Specifies the stat of the shot to modify.
- Alt. Names: StatType, ModStat, Stat
- Default: Damage
- Accepted Values: Damage, Precision | Prec, Stagger

### ModDamageType

Specifies which damage type the shot modifier applies to.
- Alt. Names: DamageType
- Default: Any
- Accepted Values: [Damage Types](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger#damage-type-triggers)

### ModStackLayer

Determines how the shot modifier stacks with other shot modifier effects.

- Alt. Names: ModLayer 
- Type: StackType
- Default: Multiply

### StoreModOnGroup

Stores the modifier on the shot group, applying to all bullets fired by the current trigger pull (including shotgun pellets, Multi Shot, Fire Shot).
- Alt. Names: StoreOnGroup
- Type: bool
- Default: true

### AccelTime

The time in seconds to reach full acceleration.
- Type: float
- Default: 1

### AccelExponent

The exponent to apply to the acceleration/deceleration curve. If set to "e", uses a continuous growth curve instead.
- Type: float | String ("e")
- Default: 1

### DecelTime

The time in seconds to fully decelerate when not firing.
- Type: float
- Default: 0.001

### DecelDelay

The time in seconds before deceleration begins. The timer starts after the weapon is next able to shoot.
- Type: float
- Default: 0

### ResetTrigger

Resets acceleration to 0 instantly when the Trigger occurs. If using a Coordinator, both Activate and Reset triggers reset acceleration.
- Alt. Names: ResetTriggerType
- Type: Trigger
- Default: Invalid
Modifies the fire rate or damage of the weapon with continuous fire. Burst weapons have burst delay reduced proportionally to fire rate increase. Compatible with FireRateMod, which is multiplied on top of the fire rate determined by this trait.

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

### EndDamageMod

The damage modifier to reach when acceleration is finished. It is a direct multiplier to damage.
- Alt. Names: AccelDamageMod
- Type: float
- Default: 1

### DamageStackLayer

Determines how this effect stacks with other damage modifier effects.

- Alt. Names: DamageLayer
- Type: StackType
- Default: Multiply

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
Modifies the fire rate or damage of the weapon with continuous fire. Burst weapons have burst delay reduced proportionally to fire rate increase. Compatible with FireRateMod, which is multiplied on top of the fire rate determined by this trait.

# Fields

### EndShotDelay

The shot delay to reach when acceleration is finished. It can be higher than the initial shot delay. Equivalent in effect to EndFireRate; only one needs to be set.
- Alt. Names: AccelShotDelay
- Type: Float
- Default: 1

### EndFireRate

The fire rate in shots per second to reach when acceleration is finished. It can be lower than the initial fire rate. Equivalent in effect to EndShotDelay; only one needs to be set.
- Alt. Names: AccelFireRate
- Type: Float
- Default: 1

### EndDamageMod

The damage modifier to reach when acceleration is finished. It is a direct multiplier to damage.
- Alt. Names: AccelDamageMod
- Type: Float
- Default: 1

### DamageStackLayer

Determines how this effect stacks with other damage modifier effects.

- Alt. Names: StackLayer, Layer
- Type: StackType
- Default: Multiply

### AccelTime

The time in seconds to reach full acceleration.
- Type: Float
- Default: 1

### AccelExponent

The exponent to apply to the acceleration/deceleration curve. If set to "e", uses a continuous growth curve instead.
- Type: Float | String ("e")
- Default: "e"

### DecelTime

The time in seconds to fully decelerate when not firing.
- Type: Float
- Default: 0.001

### DecelDelay

The time in seconds before deceleration begins. The timer starts after the weapon is next able to shoot.
- Type: Float
- Default: 0

### ResetTrigger

Resets acceleration to 0 instantly when the Trigger occurs. If using a Coordinator, both Activate and Reset triggers reset acceleration.
- Alt. Names: ResetTriggerType
- Type: Trigger
- Default: Invalid
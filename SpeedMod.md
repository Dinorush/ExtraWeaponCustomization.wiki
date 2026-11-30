When the trigger condition occurs, grants a speed modifier to the user for a duration.

# Fields

### Mod

The speed multiplier to apply. The exact calculation depends on StackType.
- Type: float
- Default: 1

### Cap

The maximum or minimum total modifier if above or below 1 respectively.
- Type: float
- Default: 0

### Duration

The length of time in seconds that the modifier lasts.
- Type: float
- Default: 0

### CombineModifiers

Combines triggers into a single accumulated amount. It begins decaying Duration seconds after the last trigger. 
- Alt. Names: Combine
- Type: bool
- Default: false

### CombineDecayTime

When CombineModifiers is enabled, specifies the time it takes for a single trigger to decay away. If 0, all accumulated triggers decay immediately.
- Alt. Names: CombineDecay, DecayTime, Decay
- Type: float
- Default: 0

### CombineCap

When CombineModifiers is enabled, specifies the maximum amount of trigger activations that can be stored. Ignored if 0.
- Type: float
- Default: 0

### StackType

Determines how multiple activations stack.

- Alt. Names: Stack
- Type: StackType
- Default: Add

### InnerStackType

When not using Add or Multiply StackType, determines how modifiers stack for a single trigger's amount.
- Alt. Names: InnerStack
- Type: StackType
- Default: Override

### StackLayer

Determines how this effect stacks with other modifier effects.

- Alt. Names: Layer
- Type: StackType
- Default: Multiply

### ApplyToTarget

If triggered by hitting another player, applies the speed modifier to the player hit rather than the user.
- Type: bool
- Default: false 

### IsPersistent

Allows this property to apply even while the property is not attached (e.g. by TempProperties). Does not apply to other targets when ApplyToTarget is enabled.

- Alt. Names: Persistent
- Type: bool
- Default: false

### Trigger

The trigger for this effect.

- Alt. Names: TriggerType
- Type: Trigger
- Default: Invalid
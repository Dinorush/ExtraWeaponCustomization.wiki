When the trigger condition occurs, grants a charge speed modifier for a duration.

# Fields

### Mod

The charge speed multiplier to apply. The exact calculation depends on StackType.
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

Determines how multiple modifiers stack.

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

### ForceUpdate

Forces the weapon to update its charge timer when this effect triggers or resets. Otherwise, changes only apply the next time the weapon begins charging.
- Type: bool
- Default: false

### Trigger

The trigger for this effect.

- Alt. Names: TriggerType
- Type: Trigger
- Default: Invalid
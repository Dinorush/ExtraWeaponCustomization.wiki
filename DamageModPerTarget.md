Upon hitting a target, grants a damage modifier specific to that target for a duration.

# Fields

### Mod

The damage multiplier to apply. The exact calculation depends on StackType.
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

Combines triggers into a single accumulated amount (per target). It begins decaying Duration seconds after the last trigger (per target). 
- Alt. Names: Combine
- Type: bool
- Default: false

### CombineDecayTime

When CombineModifiers is enabled, specifies the time it takes for a single trigger to decay away. If 0, all accumulated triggers decay immediately.
- Alt. Names: CombineDecay, DecayTime, Decay
- Type: float
- Default: 0

### StackType

Determines how multiple damage modifiers stack.

- Alt. Names: Stack
- Type: StackType
- Default: Add

### StackLayer

Determines how this effect stacks with other damage modifier effects.

- Alt. Names: Layer
- Type: StackType
- Default: Multiply

### Trigger

The trigger for this effect.

- Alt. Names: TriggerType
- Type: Trigger
  - Valid Activate Triggers: Hit, Damage, Charge
- Default: Hit
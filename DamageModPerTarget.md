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

### RefreshPrevious

Trigger applications refresh existing modifiers.
- Alt. Names: Refresh
- Type: bool
- Default: false

### DecayTime

When RefreshPrevious is enabled, specifies the time for a single stack/modifier to decay. Note: if a triggers adds several modifiers at once (e.g. Damage), this specifies the time for only one of those to decay.
- Alt. Names: Decay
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
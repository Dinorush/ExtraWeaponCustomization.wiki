When the trigger condition occurs, grants a fire rate modifier for a duration. Burst weapons have burst delay reduced proportionally (as long as shot delay > 0).

# Fields

### Mod

The fire rate multiplier to apply. The exact calculation depends on StackType.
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

### Cooldown

After being triggered, the length of time in seconds before this effect can be triggered again.
- Type: float
- Default: 0

### StackType

Determines how multiple damage modifiers stack.

- Alt. Names: Stack
- Type: StackType
- Default: Add

### StackLayer

Determines how this effect stacks with other fire rate modifier effects.

- Alt. Names: Layer
- Type: StackType
- Default: Multiply

### TriggerType

The trigger condition for this effect.

- Alt. Names: Trigger
- Type: TriggerType
- Default: Invalid

### ResetTriggerType

Clears out existing fire rate multiplier stacks when this trigger condition occurs.

- Alt. Names: ResetTrigger
- Type: TriggerType
- Default: Invalid
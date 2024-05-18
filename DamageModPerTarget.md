Upon hitting an enemy, grants a damage modifier specific to that enemy for a duration.

# Fields

### Mod

The damage multiplier to apply. The exact calculation depends on StackType.
- Type: float
- Default: 1

### Duration

The length of time in seconds that the modifier lasts.
- Type: float
- Default: 0

### StackType

Determines how multiple damage modifiers stack.

- Alt. Names: Stack
- Type: StackType
- Default: None

### ResetTriggerType

Clears out existing damage multiplier stacks when this trigger condition occurs.

- Alt. Names: ResetTrigger
- Type: TriggerType
- Default: Invalid
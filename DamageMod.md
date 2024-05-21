When the trigger condition occurs, grants a damage modifier for a duration.

# Fields

### Mod

The damage multiplier to apply. The exact calculation depends on StackType.
- Type: float
- Default: 1

### Cap

If above 1, the maximum total modifier. If below 0, the minimum total modifier. Unused if below 0.
- Type: float
- Default: -1

### Duration

The length of time in seconds that the modifier lasts.
- Type: float
- Default: 0

### StackType

Determines how multiple damage modifiers stack.

- Alt. Names: Stack
- Type: StackType
- Default: None

### TriggerType

The trigger condition for this effect.

- Alt. Names: Trigger
- Type: TriggerType
- Default: Invalid

### ResetTriggerType

Clears out existing damage multiplier stacks when this trigger condition occurs.

- Alt. Names: ResetTrigger
- Type: TriggerType
- Default: Invalid
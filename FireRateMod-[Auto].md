When the trigger condition occurs, grants a fire rate modifier for a duration. Only works correctly for fully automatic weapons.

# Fields

### Mod

The fire rate multiplier to apply. The exact calculation depends on StackType.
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
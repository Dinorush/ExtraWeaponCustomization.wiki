When the trigger condition occurs, temporarily adds a set of properties to the weapon. Properties are added immediately and can be triggered off the trigger that added them. If a property has an invalid trigger (null, "null", or "invalid"), it will automatically be triggered or reset alongside TempProperties' trigger.

# Fields

### Properties

The list of properties to add.

- Type: List[Property]
- Default: []

### Duration

The length of time in seconds that this effect lasts.

- Type: float
- Default: 0

### Override

Disables all properties that aren't a descendant of this one. Duplicate Traits may be added if all others of the same type are disabled.

- Type: bool
- Default: false

### ResetTriggersOnEnd

Resets trigger-based effects when this one ends. Modifier effects will stop working alongside this effect even if this field is disabled, but their stacks will last for their remaining duration.

- Type: bool
- Default: false
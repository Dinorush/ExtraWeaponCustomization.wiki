When the trigger condition occurs, temporarily adds a set of properties to the weapon. Properties are added immediately and can be triggered off the trigger that added them. If a property has an invalid trigger (null, "Null", or "Invalid"), it will automatically be triggered or reset alongside TempProperties' trigger.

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

### Invert

Applies properties passively and removes them while this effect is active, acting opposite to normal.
- Type: bool
- Default: false

### Trigger

The trigger for this effect. Automatically passes activates and resets to properties without a trigger themselves (excluding "Empty" triggers).
- Alt. Names: TriggerType
- Type: Trigger
- Default: Invalid
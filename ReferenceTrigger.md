Sends Applies and Resets from this property's trigger to Reference Properties with triggers.

## Fields

### Properties

The Reference Properties to send Applies and Resets to. These properties must have a Trigger field themselves.
- Type: List[Property]
- Default: []

### ResetOnTrigger

Causes Activate triggers to apply as Reset triggers to Properties.
- Type: bool
- Default: false

### Trigger

The trigger for this effect. Applications and Resets are sent to held Properties. Unlike other properties, this trigger does not need an Activate trigger.
- Alt. Names: TriggerType
- Type: Trigger
- Default: Invalid
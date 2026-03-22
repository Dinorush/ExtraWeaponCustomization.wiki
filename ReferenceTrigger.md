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

### SendToTrigger

Sends applied triggers to the trigger objects of Properties instead of immediately activating the Properties. Their trigger must be non-null. Activates them immediately if their Threshold was reached. Does not work for Reset without using ResetOnTrigger.
- Alt. Names: SendTrigger
- Type: bool
- Default: false

### SendReset

Resets Properties whenever this property resets.
- Alt. Names: SendReset
- Type: bool
- Default: true

### LoopDuration

When activated, the length of time in seconds over which the activating triggers are continuously applied to Properties. If 0 or less, sends the triggers once immediately.
- Alt. Names: Duration
- Type: float
- Default: 0

### LoopInterval

The length of time in seconds between loop iterations when looping.
- Alt. Names: Interval
- Type: float
- Default: 1

### LoopDelay

The length of time in seconds before the first loop iteration occurs.
- Alt. Names: Delay
- Type: float
- Default: 0

### LoopAddNewTriggers

Allows new triggers to be added to the list of continuously applied triggers while looping.
- Alt. Names: AddNewTriggers
- Type: bool
- Default: false

### Trigger

The trigger for this effect. Applications and Resets are sent to held Properties. Unlike other properties, this trigger does not need an Activate trigger.
- Alt. Names: TriggerType
- Type: Trigger
- Default: Invalid
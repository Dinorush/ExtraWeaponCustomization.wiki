Allows a burst to be canceled early by releasing the trigger, sprinting, or swapping weapons.

# Fields

### ShotsUntilCancel

The number of shots that are forced before a burst can be canceled.
- Alt. Names: Shots
- Type: int
- Default: 1

### RequireHold

Allows canceling the burst by releasing the trigger.
- Alt. Names: Hold
- Type: bool
- Default: true

### CancelConsumeClip

When the burst is canceled, moves the remaining burst rounds from the magazine to the reserves.
- Alt. Names: CancelConsumeMag
- Type: bool
- Default: false
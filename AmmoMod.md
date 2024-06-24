When the trigger condition occurs, grants or takes away ammo from the clip and/or reserves. Compatible with ReserveClip, although ClipChange and ReserveChange can never grant more ammo than their respective caps.

# Fields

### ClipChange
The amount of bullets to add to the clip. Decimal values accrue in the background until a whole number is reached. Negative numbers take away bullets instead. Can never grant more than the clip size.
- Alt. Names: Clip
- Type: float
- Default: 0

### ReserveChange

The amount of bullets to add to reserves. Decimal values accrue in the background until a whole number is reached. Negative numbers take away bullets instead. Can never grant more than the maximum reserve capacity.
- Alt. Names: Reserve
- Type: float
- Default: 0

### Cooldown

After being triggered, the length of time in seconds before this effect can be triggered again.
- Type: float
- Default: 0

### OverflowToReserve

Excess ammo changes in the clip overflow to reserve ammo. Applies to both negative or positive changes. Does nothing if PullFromReserve is enabled.
- Type: bool
- Default: true

### PullFromReserve

Reduces reserve ammo by the amount changed on the clip. If the change is negative, ammo is added to reserves instead.
- Type: bool
- Default: false

### TriggerType

The trigger condition for this effect.

- Alt. Names: Trigger
- Type: TriggerType
- Default: Invalid
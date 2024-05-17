When the trigger condition occurs, grants or takes away ammo from the clip and/or reserves. Compatible with ReserveClip, although ClipChange and ReserveChange can never grant more ammo than their respective caps.

# Fields

### ClipChange | Clip `[int: 0]`

The amount of bullets to add to the clip. Negative numbers take away bullets instead. Can never grant more than the clip size.

### ReserveChange | Reserve `[int: 0]`

The amount of bullets to add to reserves. Negative numbers take away bullets instead. Can never grant more than the maximum reserve capacity.

### ReserveChange | Reserve `[bool: false]`

Reduces reserve ammo by the amount changed on the clip. If the change is negative, ammo is added to reserves instead.

### TriggerType | Trigger `[TriggerType: Invalid]`

The trigger condition for this effect.


Continually grants or takes away ammo from the clip and/or reserves. Compatible with ReserveClip, although ClipChange and ReserveChange can never grant more ammo than their respective caps.

# Fields

### ClipRegen
The amount of bullets to add to the clip per second. Negative numbers take away bullets instead. Can never grant more than the clip size.
- Alt. Names: ClipChange, Clip
- Type: float
- Default: 0

### ReserveRegen

The amount of bullets to add to reserves per second. Negative numbers take away bullets instead. Can never grant more than the maximum reserve capacity.
- Alt. Names: ReserveChange, Reserve
- Type: float
- Default: 0

### ChangeAmount

The minimum amount of bullets accrued before they can be applied. Grants changes in multiples of this value.
- Type: float
- Default: 1

### OverflowToReserve

Excess ammo changes in the clip overflow to reserve ammo. Applies to both negative or positive changes. Does nothing if PullFromReserve is enabled.
- Type: bool
- Default: true

### PullFromReserve

Reduces reserve ammo by the amount changed on the clip. If the change is negative, ammo is added to reserves instead.
- Type: bool
- Default: false

### UseRawAmmo

Applies ammo changes as raw ammo values rather than bullets. Does not apply until the accrued amount exceeds 1 CostOfBullet.
- Alt. Names: UseAmmo
- Type: bool
- Default: false

### BypassReserveCap

Ammo can be added to reserves past 100% capacity.
- Alt. Names: BypassCap
- Type: bool
- Default: false

### AllowReload

Allows the gun to reload.
- Type: bool
- Default: true

### ActiveInHolster

This effect remains active while the gun is not held.
- Type: bool
- Default: true

### ResetWhileFull

Empties accumulated buffers while ammo cannot be granted or taken.
- Type: bool
- Default: true

### DelayAfterTrigger

The delay in seconds before ammo regen begins after the trigger occurs.
- Type: float
- Default: 0f

### Trigger

The trigger for DelayAfterTrigger, delaying ammo regen for the specified time. Resets immediately skip the delay.

- Alt. Names: TriggerType
- Type: Trigger
- Default: Invalid
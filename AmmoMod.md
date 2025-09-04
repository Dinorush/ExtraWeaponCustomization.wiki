When the trigger condition occurs, grants or takes away ammo from the clip and/or reserves. Compatible with ReserveClip, although ClipChange and ReserveChange can never grant more ammo than their respective caps. If given to a melee weapon, ReceiverSlot must be specified.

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

### OverflowToBounds

Excess ammo changes in the clip overflow or underflow to reserve ammo. Excess negative ammo changes in the reserves underflows to the clip. Does nothing if PullFromReserve is enabled.
- Alt. Names: OverflowToReserve, Overflow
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

### ReceiverSlot

The slot to grant ammo to. Applies to the weapon with this effect if set to None.
- Alt. Names: Slot
- Default: None
- Accepted values:
  - None
  - Main | Primary
  - Special | Secondary
  - Tool | Class

### Trigger

The trigger for this effect. Resets will clear any bullets in the decimal buffers.

- Alt. Names: TriggerType
- Type: Trigger
- Default: Invalid
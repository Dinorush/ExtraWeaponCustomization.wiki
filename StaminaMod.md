When the trigger condition occurs, grants or takes away stamina from the user.

# Fields

### StaminaChange
The fraction of stamina to give to the user (e.g. 0.2 = 20%). Negative values take stamina away instead.
- Alt. Names: StaminaChangeRel, StaminaRel, Stamina
- Type: float
- Default: 0

### Cap

Maximum or minimum stamina the change is bounded by. Ignored if less than 0.
- Alt. Names: CapRel
- Type: float
- Default: -1

### CancelRegen

Cancels stamina regen when this effect is triggered, applying the `StaminaTimeBeforeResting` delay.
- Type: bool
- Default: false

### ApplyToTarget

If triggered by hitting another player, applies the stamina change to the player hit rather than the user.
- Type: bool
- Default: false 

### Trigger

The trigger for this effect.

- Alt. Names: TriggerType
- Type: Trigger
- Default: null
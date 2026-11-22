When the trigger condition occurs, grants or takes away health from the user. Cannot exceed 100% health.

# Fields

### HealthChangeRel
The fraction of health to give to the user (e.g. 0.2 = 20%). Negative values take health away instead.
- Alt. Names: HealthRel, HealRel, HealthChange, Health, Heal
- Type: float
- Default: 0

### CapRel

Maximum or minimum health the change is bounded by. Ignored if less than 0.
- Alt. Names: Cap
- Type: float
- Default: -1

### CancelRegen

Cancels health regen when this effect is triggered, applying the `healthRegenStartDelayAfterDamage` delay.
- Type: bool
- Default: false

### StopBleed

Stops active ExtraEnemyCustomization bleeds when triggered.
- Type: bool
- Default: false

### ApplyToTarget

If triggered by hitting another player, applies the health change to the player hit rather than the user.
- Type: bool
- Default: false 

### EnableDamageFX

If heal is negative, applies flinching and screen flash.
- Type: bool
- Default: true

### Trigger

The trigger for this effect.

- Alt. Names: TriggerType
- Type: Trigger
- Default: Invalid
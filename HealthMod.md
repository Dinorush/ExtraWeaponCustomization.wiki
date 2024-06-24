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

### Cooldown

After being triggered, the length of time in seconds before this effect can be triggered again.
- Type: float
- Default: 0

### TriggerType

The trigger condition for this effect.

- Alt. Names: Trigger
- Type: TriggerType
- Default: Invalid
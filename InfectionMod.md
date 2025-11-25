When the trigger condition occurs, grants or takes away infection from the user.

# Fields

### InfectionChangeRel
The fraction of infection to give to the user (e.g. 0.2 = 20%). Negative values disinfect instead.
- Alt. Names: InfectionRel, InfectRel, InfectionChange, Infection, Infect
- Type: float
- Default: 0

### CapRel

Maximum or minimum infection the change is bounded by. Ignored if less than 0.
- Alt. Names: Cap
- Type: float
- Default: -1

### ApplyToTarget

If triggered by hitting another player, applies the infection to the player hit rather than the user.
- Type: bool
- Default: false

### ApplyToBots

Allows this effect to apply to bots.
- Type: bool
- Default: true

### EnableFX

Enables screen splatters and sound effects.
- Type: bool
- Default: true

### Trigger

The trigger for this effect.

- Alt. Names: TriggerType
- Type: Trigger
- Default: Invalid
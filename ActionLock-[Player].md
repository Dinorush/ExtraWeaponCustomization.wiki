When triggered, prevents the player from performing certain actions for a time. Only active while the weapon is equipped.

# Fields

### Actions

Determines which actions to lock. Multiple actions can be locked in the same string.
- Alt. Names: Action
- Accepted Values:
  - None (Default): No restrictions.
  - Swap: Prevents swapping weapons or sprinting.
  - Sprint: Prevents sprinting.
  - Fire | Shoot: Prevents firing the weapon. [Gun]
  - Reload: Prevents reloading the weapon. [Gun]
  - Aim: Prevents aiming the weapon. [Gun]

### Duration

The length of time in seconds that the lock lasts.
- Type: float
- Default: 0

### Trigger

The trigger for this effect.

- Alt. Names: TriggerType
- Type: Trigger
- Default: Invalid
Damaging an enemy applies a Bio Tracker ping.

# Fields

### CooldownPerTarget

After applying a ping to an enemy, the length of time in seconds before another ping can be applied to that enemy.

- Type: float
- Default: 0

### Trigger

The trigger for this effect. Only applies to enemies. Resets will not clear pings, only cooldowns and accumulated triggers.

- Alt. Names: TriggerType
- Type: Trigger
  - Valid Activate Triggers: Empty, PreHit, Hit, Damage, Charge, Stagger
- Default: Hit
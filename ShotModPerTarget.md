Upon hitting a target, grants a modifier to shot/melees specific to that target for a duration.

# Fields

### Mod

The shot modifier to apply. The exact calculation depends on StackType.
- Type: float
- Default: 1

### StatType

Specifies the stat of the shot to modify.
- Alt. Names: ModStatType, ModStat, Stat
- Default: Damage
- Accepted Values: Damage, Precision | Prec, Stagger, Backstab

### DamageType

Specifies which damage type this effect modifies.
- Alt. Names: ModDamageType
- Default: Any
- Accepted Values: [Damage Types](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger#damage-type-triggers)

### Cap

The maximum or minimum total modifier if above or below 1 respectively.
- Type: float
- Default: 0

### Duration

The length of time in seconds that the modifier lasts.
- Type: float
- Default: 0

### CombineModifiers

Combines triggers into a single accumulated amount (per target). It begins decaying Duration seconds after the last trigger (per target). 
- Alt. Names: Combine
- Type: bool
- Default: false

### CombineDecayTime

When CombineModifiers is enabled, specifies the time it takes for a single trigger to decay away. If 0, all accumulated triggers decay immediately.
- Alt. Names: CombineDecay, DecayTime, Decay
- Type: float
- Default: 0

### CombineCap

When CombineModifiers is enabled, specifies the maximum amount of trigger activations that can be stored. Ignored if 0.
- Type: float
- Default: 0

### StackType

Determines how multiple damage modifiers stack.

- Alt. Names: Stack
- Type: StackType
- Default: Add

### InnerStackType

When not using Add or Multiply StackType, determines how modifiers stack for a single trigger's amount.
- Alt. Names: InnerStack
- Type: StackType
- Default: Override

### StackLayer

Determines how this effect stacks with other damage modifier effects.

- Alt. Names: Layer
- Type: StackType
- Default: Multiply

### StoreOnGroup

Stores the modifier on the shot group, applying to all bullets fired by the current trigger pull (including shotgun pellets, Multi Shot, Fire Shot).
- Alt. Names: StoreModOnGroup
- Type: bool
- Default: true

### CalcWhenHit

(Pre-v3 Legacy System) Calculates the modifier when damage is dealt rather than storing it on the shot.
- Type: bool
- Default: false

### Trigger

The trigger for this effect.

- Alt. Names: TriggerType
- Type: Trigger
  - Requires [Hit Triggers](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger#hit-triggers)
- Default: Hit
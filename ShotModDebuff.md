Upon hitting a target, grants a modifier to all players' shot/melees on that target for a duration.

# Fields

### Mod

The shot modifier to apply. The exact calculation depends on StackType.
- Type: float
- Default: 1

### StatType

Specifies the stat of the shots/melees to modify.
- Alt. Names: ModStatType, ModStat, Stat
- Default: Damage
- Accepted Values: Damage, Precision | Prec, Stagger, Backstab

### DamageType

Specifies which damage type this debuff modifies.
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

Combines triggers into a single accumulated amount. It begins decaying Duration seconds after the last trigger. 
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

Determines how multiple modifiers stack.

- Alt. Names: Stack
- Type: StackType
- Default: Add

### InnerStackType

When not using Add or Multiply StackType, determines how modifiers stack for a single trigger's amount.
- Alt. Names: InnerStack
- Type: StackType
- Default: Override

### StackLayer

Determines how this effect stacks with other modifier effects.

- Alt. Names: Layer
- Type: StackType
- Default: Multiply

### DebuffID

The debuff ID to apply this debuff to. 0 applies to all weapons.
- Type: uint | string
- Default: 0

### GlobalID

The global ID to store the modifier on. If not 0, all players that apply the debuff share the same modifier rather than creating separate modifiers. Can be used across different properties if the fields are exactly the same (barring Trigger).
- Type: uint | string
- Default: 0

### Trigger

The trigger for this effect.

- Alt. Names: TriggerType
- Type: Trigger
  - Requires [Hit Triggers](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger#hit-triggers)
- Default: Hit
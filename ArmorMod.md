When the trigger condition occurs, grants damage reduction (armor) for a duration. Damage taken is divided by the total armor, e.g. 2 armor = 1/2 damage, or 5 armor = 1/5 damage.

# Fields

### Mod

The armor to apply. The exact calculation depends on StackType.
- Type: float
- Default: 1

### Immune

Makes the user immune to damage, fully canceling damage and removing aim punch effects.
- Alt. Names: Immunity
- Type: bool
- Default: false

### DamageType

Specifies which damage type this effect modifies.
- Alt. Names: ModDamageType
- Default: Any
- Accepted Values: [Player Damage Types](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger#player-damage-type-triggers)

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

Determines how multiple armor modifiers stack.

- Alt. Names: Stack
- Type: StackType
- Default: Add

### InnerStackType

When not using Add or Multiply StackType, determines how modifiers stack for a single trigger's amount.
- Alt. Names: InnerStack
- Type: StackType
- Default: Override

### StackLayer

Determines how this effect stacks with other armor modifier effects.

- Alt. Names: Layer
- Type: StackType
- Default: Multiply

### ApplyToTarget

If triggered by hitting another player, applies the armor modifier to the player hit rather than the user.
- Type: bool
- Default: false 

### GlobalID

The global ID to store the modifier on. If not 0, all players that apply the buff share the same modifier rather than creating separate modifiers. Can be used across different properties if the fields are exactly the same (barring Trigger).
- Type: uint | string
- Default: 0

### Trigger

The trigger for this effect.

- Alt. Names: TriggerType
- Type: Trigger
- Default: Invalid
Upon hitting a target, applies a global armor shred/pierce to the target for a duration.

# Fields

### Mod

The armor shred to apply, where 1 = none and 2 = full shred. If the total armor shred is > 2, damage is increased linearly. (E.g. 2.5 shred = 1.5x damage)
- Type: float
- Default: 1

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
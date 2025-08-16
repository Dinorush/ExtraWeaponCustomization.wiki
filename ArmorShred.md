Upon hitting a target, applies a global armor modifier to the target for a duration. All armor shred debuffs are combined multiplicatively.

# Fields

### Mod

The armor effectiveness to apply, where 0 = no armor and 1 = full armor. The exact calculation depends on StackType.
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

### DebuffID

The debuff ID to apply this debuff to. 0 applies to all weapons.
- Type: uint | string
- Default: 0

### GlobalID

The global ID to store the modifier on. Ignored if 0. Debuffs with the same GlobalID will use the same modifier rather than managing their own modifiers independently, regardless of which player it came from. GlobalID should only be shared with debuffs that have the same exact fields; behavior is undefined otherwise.
- Type: uint | string
- Default: 0

### Trigger

The trigger for this effect.

- Alt. Names: TriggerType
- Type: Trigger
  - Valid Activate Triggers: Empty, Prehit, Hit, Damage, Charge, Stagger
- Default: Hit
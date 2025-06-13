Applies a modifier to shots/melees depending on the user's current health.

# Fields

### ModAtMin

The shot modifier to apply when at HealthMinRel.
- Type: float
- Default: 1

### ModAtMax

The shot modifier to apply when at HealthMxaRel.
- Type: float
- Default: 1

### HealthMinRel

The fraction of health at or below which ModAtMin applies.
- Alt. Names: HealthMin
- Type: float
- Default: 0

### HealthMaxRel

The fraction of health at or above which ModAtMax applies.
- Alt. Names: HealthMax
- Type: float
- Default: 1

### Exponent

The exponent used when interpolating the mod from ModAtMin to ModAtMax.
- Type: float
- Default: 1

### FlipExponent

Flips the exponent curve applied to interpolation. Useful if ModAtMin is greater than ModAtMax. Specifically, this changes the value used in interpolation from `(Health - HealthMin)^Exponent` to `(HealthMax - Health)^Exponent`.
- Alt. Names: Flip
- Type: bool
- Default: false

### StatType

Specifies the stat to modify.
- Alt. Names: ModStatType, ModStat, Stat
- Default: Damage
- Accepted Values: Damage, Precision | Prec, Stagger

### DamageType

Specifies which damage type this effect modifies.
- Alt. Names: ModDamageType
- Default: Any
- Accepted Values: [Damage Types](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger#damage-type-triggers)

### StackLayer

Determines how this effect stacks with other modifier effects.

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
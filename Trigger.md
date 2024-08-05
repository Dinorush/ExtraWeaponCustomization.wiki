The object used to determine what causes an effect to occur. The base trigger attached to an effect accepts 2 formats:
- A single trigger, represented as a string or object.
- A full Trigger Coordinator object (see below).

# Trigger

Triggers may be expressed as a string with the name of a trigger OR as an object with the field "Name" matching the corresponding trigger. The object format may be used if the trigger contains fields you wish to modify.

- Basic Triggers
  - Fire | Shot: Triggers after a shot is fired.
  - Reload: Triggers when a reload updates the bullets in the magazine.
  - Wield: Triggers when swapping to the weapon.
  - Bullet Landed: Triggers when a bullet hits anything.
- Damage Type Triggers
  - Hit: Triggers after damage is dealt to an enemy.
  - Damage: Triggers after damage is dealt to an enemy, applying an activation for each damage dealt.
    - Has expanded fields.
  - Kill: Triggers after killing an enemy.

## Basic Triggers

Triggers with no customization.

## Damage Type Triggers

Triggers that may be restricted to damage that contains all specified types. Can be specified in the name (anywhere) or as a field. Set to Any by default. Accepted types:

- Any
- Bullet
- Explo (Explosive)
- DOT (Damage Over Time)
- Prec | Weakspot

### DamageType

Field that may be used to specify the damage type rather than the name.

- Alt. Names: Type
- Type: DamageType
- Default: Any

## Damage Trigger

Triggers after damage is dealt to an enemy, applying an activation for each damage dealt.

### Cap

The maximum amount of damage a single trigger will accept (activations are clamped to the Cap). Ignored if 0 or less.

- Type: float
- Default: 0

# Trigger Coordinator

The Trigger Coordinator object allows for greater customization beyond a single trigger. You may specify multiple different triggers for an effect, specify triggers to reset the effect, and more.

## Trigger Coordinator Fields

### Activate

The trigger(s) that store an effect activation. Must have at least one trigger. If Apply is empty, the activations apply immediately.
- Alt. Names: Triggers, Trigger
- Type: List[Trigger] | Trigger

### Apply

The trigger(s) that apply stored effect activations. If empty, the activations apply immediately.
- Type: List[Trigger] | Trigger

### Reset

The trigger(s) that reset the effect. Also clears stored activations.
- Alt. Names: Triggers, Trigger
- Type: List[Trigger] | Trigger

### Cap

The maximum number of stored triggers. Any activations past the cap are ignored. Ignored if 0.

- Type: int
- Default: 0

### Cooldown

After an Activate trigger occurs, the length of time in seconds before any activations can occur again.

- Type: float
- Default: 0

### CooldownOnApply

After an Apply trigger occurs, the length of time in seconds before any activations can occur again.

- Type: float
- Default: 0

### Chance

The chance for Activate triggers to occur. Does not cause a Cooldown if the chance failed.

- Type: float
- Default: 1
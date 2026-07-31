The object used to determine what causes an effect to occur. The base trigger attached to an effect accepts 2 formats:
- A single trigger, represented as a string or object.
- A full Trigger Coordinator object (see below).

# Trigger

Triggers may be expressed as a string with the name of a trigger OR as an object with the field "Name" matching the corresponding trigger. The object format may be used if the trigger contains fields you wish to modify.

- [Basic Triggers](#basic-triggers)
  - **null** | **Invalid**: No trigger.
    - Effects with no trigger are automatically triggered by TempProperties.
    - null can be used instead of "null" (the raw null value rather than a string)
  - **Empty**: Signifies an empty trigger.
    - Useful to prevent an effect with no trigger from being automatically triggered by TempProperties.
    - Null is preferred otherwise.
  - **Setup | Init | Drop**: Triggers when dropping into the level.
    - Can restrict to "Host" or "Client" by adding them to the name.
    - Triggers even if the property cannot receive triggers normally.
  - **Aim | Zoom In**: Triggers when entering aim down sights.
  - **Aim End | Zoom Out**: Triggers when exiting aim down sights.
  - [Clip | Mag](#clip-triggers): Triggers whenever the weapon's magazine changes, applying activations depending on the current amount of shots in the mag.
    - Has expanded fields.
  - **Pre Fire | Pre Shot | Pre Swing**: Triggers before a shot is fired or at the start of a melee swing.
  - **Fire | Shot | Swing**: Triggers after a shot is fired or at the end of a melee swing.
  - **Start Firing**: Triggers when the user starts firing, before the first shot fires. [Gun]
    - On burst guns, triggers at the start of a burst.
    - On semi-auto guns, triggers before each shot.
  - **End Firing | Stop Firing**: Triggers when the user stops firing, after the last shot fires. [Gun]
    - On burst guns, triggers at the end of a burst.
    - On semi-auto guns, triggers after each shot.
  - **Reload**: Triggers when a reload updates the bullets in the magazine.
  - **Reload Start**: Triggers when a reload is started.
  - **Unwield**: Triggers when swapping off the weapon.
  - **Wield**: Triggers when swapping to the weapon.
  - **Charge Start**: Triggers when the weapon starts charging.
  - [Charge End](#charge--charge-landed-triggers): Triggers when the weapon stops charging, applying an activation for the corresponding charge strength.
    - Inherits Charge fields. (see under Damage Type Triggers)
  - [Charge Swing](#charge--charge-landed-triggers): Triggers when a melee swings, applying an activation for the corresponding charge strength.
    - Inherits Charge fields. (see under Damage Type Triggers)
  - **Bullet Landed | Melee Landed**: Triggers when a bullet or melee hits anything.
    - Inherits MaxPerShot from Damage Type Triggers.
    - Can restrict to terrain only by using **Bullet Landed Terrain**.
  - **Shrapnel Landed**: Triggers when a shrapnel hits anything.
    - Inherits MaxPerShot from Damage Type Triggers.
    - Can restrict to terrain only by using **Shrapnel Landed Terrain**.
  - [Charge Landed](#charge--charge-landed-triggers): Triggers when a melee hits anything, applying an activation for the corresponding charge strength.
    - Inherits Charge fields. (see under Damage Type Triggers)
    - Can restrict to terrain only by using **Charge Landed Terrain**.
  - [Health](#health--infection-triggers): Triggers whenever the user's health changes, applying activations depending on the current health.
    - Has expanded fields.
  - [Infection](#health--infection-triggers): Triggers whenever the user's infection changes, applying activations depending on the current infection.
    - Has expanded fields.
  - **Crouch**: Triggers when entering crouch.
  - **Crouch End | Uncrouch | Stand**: Triggers when standing/leaving crouch.
  - **Sprint | Run**: Triggers when sprinting starts.
  - **Sprint End | Run End**: Triggers when sprinting ends, including by jumps.
  - **Jump**: Triggers when jumping or falling.
  - **Jump End**: Triggers when landing.
  - **Key | Key Down**: Triggers when the specified key is pressed.
    - Specify the key or config bind (1-4) at the end of the name. Config binds are preferred to allow players to adjust the keybind.
      - E.g. `KeyConfig1`, `KeyV`.
  - **Key Up**: Triggers when the specified key is released.
    - Specify the key or config bind (1-4) at the end of the name. Config binds are preferred to allow players to adjust the keybind.
      - E.g. `KeyUpConfig2`, `KeyUpB`.
    - Held keys are also released when the weapon is holstered.
  - **Sentry**: Triggers when the sentry is deployed.
    - Only usable by held sentries.
  - **SentryPickup | SentryHeld**: Triggers when the sentry is picked up.
    - Only usable by held sentries.
  - [Reference](#reference-triggers): Triggers when the referenced property invokes a callback event.
    - Can use the format "Reference[ID]" to specify the property's ID in the name.
      - e.g. "ReferenceSomeProperty".
    - Has expanded fields.
  - [Mod Sync](#mod-sync-triggers): Triggers when the inner trigger occurs, applying amount equal to a referenced Mod effect.
    - Can use the format "[ID]Sync[Activate]" to specify the trigger and referenced ID in its name (e.g. "GrowthSyncKill").
    - Has expanded fields.
- [Damage Type Triggers](#damage-type-triggers)
  - **Pre Hit**: Triggers before damage is dealt to a target.
  - **Hit**: Triggers after damage is dealt to a target.
  - [Miss](#miss-triggers): Triggers after failing to land hits.
    - Has different fields than other Damage Type Triggers.
  - [Damage](#damage-triggers): Triggers after damage is dealt to a target, applying an activation for each damage dealt.
    - Has expanded fields.
  - [Charge](#charge--charge-landed-triggers): Triggers after damage is dealt to a target, applying an activation for the corresponding charge strength.
    - Has expanded fields.
  - [Backstab](#charge--charge-landed-triggers): Triggers after damage is dealt to a target, applying an activation for the corresponding backstab bonus.
    - Has expanded fields. (Same as Charge, but using backstab bonus instead)
  - [Stagger](#stagger-triggers): Triggers after staggering an enemy.
    - Has expanded fields.
  - [Kill](#kill-triggers): Triggers after killing an enemy.
    - Has expanded fields.
  - [Per Target](#per-target-triggers): Stores and applies triggers per target. Operates differently from other Damage Type Triggers.
    - Can use the format "Per[Activate]On[Apply]" to specify its triggers in its name (e.g. "PerHitOnKill").
    - Has expanded fields.
- [Player Damage Type Triggers](#player-damage-type-triggers)
  - **Hit Taken**: Triggers after the user takes damage.
  - [Damage Taken](#damage-taken-triggers): Triggers after the user takes damage, applying an activation for each damage taken.
    - Has expanded fields.

All triggers have the "Amount" field:

### Amount

The amount of activations to apply when triggered.
- Alt. Names: TriggerAmount
- Type: float
- Default: 1

## Hit Triggers

List of triggers that are applicable for Effects that require hitting a living target.
- Empty
- Prehit
- Hit
- Damage
- Charge
- Backstab
- Stagger
- Per Target

## Basic Triggers

Triggers with no customization beyond Amount unless otherwise stated.

## Clip Triggers

0 amount triggers are included if the effect with this trigger has a StackType of Override/None.

### AmountAtMin

The activation amount when at ClipMin. Multiplies with Amount.
- Alt. Names: TriggerAmountAtMin
- Type: float
- Default: 1

### AmountAtMax

The activation amount when at ClipMax. Multiplies with Amount.
- Alt. Names: TriggerAmountAtMax
- Type: float
- Default: 1

### ClipMin

The number of shots in the magazine at which AmountAtMin applies.
- Type: int
- Default: 0

### ClipMax

The number of shots in the magazine at which AmountAtMax applies. Prioritized over ClipMin.
- Type: int
- Default: 1

### ClipMinRel

Overrides ClipMin if at least 0. The fraction of ammo in the magazine at which AmountAtMin applies. 
- Type: float
- Default: -1

### ClipMaxRel

Overrides ClipMax if at least 0. The fraction of ammo in the magazine at which AmountAtMax applies. Prioritized over ClipMinRel.
- Type: float
- Default: -1

### Exponent

The exponent used when interpolating the amount from AmountAtMin to AmountAtMax.
- Type: float
- Default: 1

### FlipExponent

Flips the exponent curve applied to interpolation. Useful if AmountAtMin is greater than AmountAtMax. Specifically, this changes the value used in interpolation from `(Clip - ClipMin)^Exponent` to `(ClipMax - Clip)^Exponent`.
- Alt. Names: Flip
- Type: bool
- Default: false

## Health & Infection Triggers

0 amount triggers are included if the effect with this trigger has a StackType of Override/None.

Health and Infection triggers function identically, but fields with Health names are replaced with Infection and vice versa.

### AmountAtMin

The activation amount when at HealthMinRel. Multiplies with Amount.
- Alt. Names: TriggerAmountAtMin
- Type: float
- Default: 1

### AmountAtMax

The activation amount when at HealthMaxRel. Multiplies with Amount.
- Alt. Names: TriggerAmountAtMax
- Type: float
- Default: 1

### HealthMinRel | InfectionMinRel

The fraction of health at or below which AmountAtMin applies.
- Alt. Names: HealthMin | InfectionMin
- Type: float
- Default: 0

### HealthMaxRel | InfectionMaxRel

The fraction of health at or above which AmountAtMax applies. Prioritized over HealthMinRel.
- Alt. Names: HealthMax | InfectionMax
- Type: float
- Default: 1

### Exponent

The exponent used when interpolating the amount from AmountAtMin to AmountAtMax.
- Type: float
- Default: 1

### FlipExponent

Flips the exponent curve applied to interpolation. Useful if AmountAtMin is greater than AmountAtMax. Specifically, this changes the value used in interpolation from `(Health - HealthMin)^Exponent` to `(HealthMax - Health)^Exponent`.
- Alt. Names: Flip
- Type: bool
- Default: false

### AllowBeyondBounds

Allows the trigger to occur if the fraction of health is below HealthMinRel or above HealthMaxRel.
- Type: bool
- Default: true

## Reference Triggers

Not to be confused with the property. Triggers when the referenced property invokes a callback event. Check a particular property's wiki page to see if it has any. The property's ID can be used in place of the name or set using the ID field.

### ID

The unique ID to reference.
- Type: int | string
- Default: 0

### Callback

The callback event to trigger from. Uses the property's default callback if unspecified.
- Type: string
- Default: ""

## Mod Sync Triggers

Triggers when the inner trigger occurs, applying an amount equal to the stored stacks on the referenced Mod. To define triggers in the object format, use the name "Mod Sync". To define triggers in the name format, use "[ID] Sync [Apply]", such as "Growth Sync Kill".

### Activate

The inner trigger that causes this trigger to occur. If the synced Mod requires a target, e.g. "ShotModPerTarget", this trigger must be a [Hit Trigger](#hit-triggers) or Kill.
- Alt. Names: Trigger
- Type: Trigger

### ID

The unique ID to reference. Must reference a valid Mod.
- Alt. Names: ReferenceID
- Type: int | string
  - Valid Mods: Armor Shred, Fire Rate Mod, Recoil Mod, Reload Mod, Shot Mod, Shot Mod Debuff, Shot Mod Per Target, Speed Mod, Spread Mod
- Default: 0

### Cap

The maximum amount of activations to apply. Ignored if 0 or less.
- Type: float
- Default: 0

### Threshold

The minimum amount of activations required to apply them.
- Type: float
- Default: 0

### ApplyAboveThreshold

Reduces the applied amount by Threshold.
- Type: bool
- Default: false

### OverrideAmount

Forces the total applied amount to be Amount.
- Alt. Names: ApplyOverrideAmount, ApplyAmount
- Type: bool
- Default: false

## Damage Type Triggers

Triggers that may be restricted to damage containing certain types. Types are specified in the name (anywhere). Type restrictions combine with AND conditions. Use the pipe character '|' to specify OR conditions between different type combinations. Set to Any by default. Accepted types:

- Any
- Bullet = Melee
- Explo (Explosive)
- DOT (Damage Over Time)
- Shrapnel
- Glue (Foam)
- Body
- Prec = Weakspot
- Armor
- Flesh (Unarmored)
- Foamed (Target is foamed)
- Unfoamed (Target is not foamed)
- Staggered
- Unstaggered
- Enemy
- Player = Friendly
- Lock

Players and locks always use Body, Flesh, Unfoamed, and Unstaggered types.

### MinBackstabRequired

The minimum backstab bonus needed for the trigger to register a hit.
- Alt. Names: MinBackstab
- Type: float
- Default: 0

### MaxBackstabRequired

The maximum backstab bonus allowed for the trigger to register a hit.
- Alt. Names: MaxBackstab
- Type: float
- Default: 1

### UniqueThreshold

The number of activations the trigger must accrue on at least one unique target before it allows an activation to apply. *Does not apply to Kill.
- Type: float
- Default: 0

### UniqueCap

The maximum number of activations the trigger can accrue on a unique target before it no longer allows an activation to apply. Ignored if 0 or less. *Does not apply to Kill.
- Type: float
- Default: 0

### UniqueConsumeOnTrigger

When a trigger occurs, decrease the accrued activations per target by UniqueThreshold.
- Alt. Names: UniqueDecreaseOnTrigger
- Type: bool
- Default: true

### MaxPerShot

The maximum number of hits from a single bullet/melee/explosion/DOT that will activate the trigger. UniqueThreshold will stop counting once this limit is reached. Ignored if 0.
- Type: int
- Default: 0

## Miss Triggers

Triggers after failing to land hits. Damage types specify the type of hit needed to avoid a miss. If a Bullet or Explosive damage type is used, it only checks attacks from that source. Projectiles check for a miss when they disappear.

### RequiredHits

The minimum number of hits required to avoid a miss.
- Type: int
- Default: 1

## Damage Triggers

### Cap

The maximum amount of damage a single trigger will accept (activations are clamped to the Cap). Ignored if 0 or less.

- Type: float
- Default: 0

### ClampToHealth

Clamps damage to the max health of the target.
- Alt. Names: Clamp
- Type: bool
- Default: true

### IgnoreInnateMod

Ignores modifiers applied to damage by boosters and GtfXP (damage triggers only).
- Alt. Names: IgnoreInnateMods, IgnoreXpMods, IgnoreXpMod
- Type: bool
- Default: false

## Charge & Charge Landed Triggers

### Min

The modifier applied to amount when at MinRequired charge.
- Type: float
- Default: 0

### Max

The modifier applied to amount when at MaxRequired charge.
- Type: float
- Default: 1

### Exponent

The exponent used in calculations between MinRequired and MaxRequired charge.
- Type: float
- Default: 3

### MinRequired

The minimum amount of charge that will apply an activation.
- Alt. Names: MinReq
- Type: float
- Default: 0

### MaxRequired

The maximum amount of charge that will apply an activation.
- Alt. Names: MaxReq
- Type: float
- Default: 1

## Stagger Triggers

### MaxDelay

The maximum allowed delay in seconds between hitting the enemy and it staggering.
- Alt. Names: Delay
- Type: float
- Default: 0.5

### RequireLastHit

Requires the parent weapon to have your last hit on the target.
- Alt. Names: LastHit
- Type: bool
- Default: true

### IncludeLimbBreak

Includes limb breaks as a stagger.
- Alt. Names: LimbBreak
- Type: bool
- Default: true

## Kill Triggers

### MaxDelay

The maximum allowed delay in seconds between hitting the enemy and it dying.
- Alt. Names: Delay
- Type: float
- Default: 0.5

### RequireLastHit

Requires the parent weapon to have your last hit on the target.
- Alt. Names: LastHit
- Type: bool
- Default: true

## Per Target Triggers

Unlike other triggers, holds two triggers - one to store activations per target and another to determine when to apply to that target. Stored activations are applied as a single batch: `Amount * stored activations`. To define triggers in the object format, use the name "Per Target". To define triggers in the name format, use "Per [Activate] On [Apply]", such as "Per Hit On Kill".

### Activate

The trigger that stores effect activations.
- Alt. Names: Store
- Type: Trigger
- Valid Triggers: [Hit Triggers](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger#hit-triggers)

### Apply

The trigger that applies stored effect activations.
- Type: Trigger
- Valid Triggers: [Hit Triggers](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger#hit-triggers), Kill

### Cancel

The trigger that resets stored effect activations.
- Alt. Names: Reset
- Type: Trigger
- Valid Triggers: [Hit Triggers](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger#hit-triggers)

### Cap

The maximum Amount that can be applied at once. Ignored if 0.
- Type: float
- Default: 0

### Threshold

The minimum Amount that must be accrued before it can be applied.
- Type: float
- Default: 0

### ActivateScaleWithFalloff

Scales stored activation amounts by the falloff of the hit.
- Type: bool
- Default: false

### ApplyAboveThreshold

Reduces stored amount by Threshold when applied.
- Type: bool
- Default: false

### OverrideAmount

Forces the total applied amount to be Amount.
- Alt. Names: ApplyOverrideAmount, ApplyAmount
- Type: bool
- Default: false

## Player Damage Type Triggers

Triggers that may be restricted to player damage containing certain types. Types are specified in the name (anywhere). Type restrictions combine with AND conditions. Use the pipe character '|' to specify OR conditions between different type combinations. Set to Any by default. Accepted types:

- Any
- Enemy
- Tentacle = Tongue
- Shooter
- Melee
- Bleed
- Player = Friendly
- Bullet
- Explo (Explosive)
- DOT (Damage Over Time)
- Shrapnel
- Heal (negative HealthMod damage)
- Syringe
- Fall

## Damage Taken Triggers

### Cap

The maximum amount of damage a single trigger will accept (activations are clamped to the Cap). Ignored if 0 or less.

- Type: float
- Default: 0

# Trigger Coordinator

The Trigger Coordinator object allows for greater customization beyond a single trigger. You may specify multiple different triggers for an effect, specify triggers to reset the effect, and more.

## Trigger Coordinator Trigger Holders

The separate categories triggers can be used in. Each inherits the common Trigger Holder fields (see below).

### Activate

The trigger(s) that store and apply effect activations. Must have at least one trigger.
- Alt. Names: Triggers, Trigger
- Type: List[Trigger] | Trigger

### Reset

The trigger(s) that reset the effect and clears stored activations.
- Type: List[Trigger] | Trigger

## Trigger Holder Fields

The fields for any given Holder category (Activate, Reset). Specify a category by prefixing it on the field name, e.g. ResetChance. Fields without a prefix default to Activate.

### Apply

The trigger(s) that apply stored effect activations. If empty, the activations apply immediately.
- Type: List[Trigger] | Trigger

### Cancel

The trigger(s) that reset stored effect activations.
- Type: List[Trigger] | Trigger

### Chance

The chance for triggers to occur. Does not cause a Cooldown if the chance failed.

- Type: float
- Default: 1

### Cap

The maximum number of stored triggers. Any activations past the cap are ignored. Ignored if 0.

- Type: float
- Default: 0

### Threshold

The minimum number of stored triggers that must be accrued before they can be applied.

- Type: float
- Default: 0

### Cooldown

After an Activate trigger occurs, the length of time in seconds before any activations can occur again.

- Type: float
- Default: 0

### CooldownThreshold

The number of stored triggers that must be accrued before Cooldown applies.
- Type: float
- Default: 0

### ResetDelay

Delay in seconds after the last activation before stored triggers are cleared and triggers are reset. Ignored if 0. *Activate must specify ActivateResetDelay for this field.
- Type: float
- Default: 0

### ConsumeThreshold

When Threshold is reached, decrease the tracked activations by Threshold. Stored activations are not affected.
- Type: bool
- Default: false

### ThresholdOffset

Starts the Threshold with a partial amount of progress on drop.
- Type: float
- Default: 0

### AllowOnce

When activations have been Applied, prevents further activations until a Reset occurs.
- Type: bool
- Default: false

### ApplyDelay

Delay in seconds after Apply triggers occur before the stored activations are applied. Resets will clear any applications still in the delay. If a list is provided, the stored activations are applied at every delay. *Reset cannot use the list format.
- Alt. Names: Delay
- Type: float | List[float]
- Default: 0

### CancelReduceAmount

When a Cancel occurs, reduces stored and tracked activations by the specified amount, removing the most recent first. If 0, clears all activations.
- Type: float
- Default: 0

### CancelApplyDelay

When a Cancel occurs, clears any delayed applications.
- Alt. Names: CancelDelay
- Type: bool
- Default: false

## Trigger Coordinator Fields

Additional fields stored exclusively on the Trigger Coordinator.

### CooldownOnApply

After an Apply trigger occurs, the Cooldown applied to Activate.
- Type: float
- Default: 0

### CooldownOnApplyThreshold

The number of Apply triggers that must occur before CooldownOnApply applies. Unlike other thresholds, is not dependent on total stored triggers and only increments by 1 with every application.
- Type: int
- Default: 1

### ApplyAboveThreshold

Only applies the stored activations that were stored when or after Threshold was reached. The most recent triggers are prioritized.
- Type: bool
- Default: false

### ApplyOverrideAmount

Forces the total applied amount to match this value. Ignored if 0 or less. Uses most recently stored activations until the override amount is reached; underflow or overflow are fixed by modifying the oldest trigger.
- Alt. Names: ApplyAmount
- Type: float
- Default: 0

### ResetPreviousOnly

Reset triggers only reset previous activations, allowing newly accumulated triggers to apply. Accumulated triggers are cleared if they fail to apply.

- Alt. Names: ResetPrevious
- Type: bool
- Default: false
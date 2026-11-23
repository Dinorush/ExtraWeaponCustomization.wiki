The object used to determine what causes an effect to occur. The base trigger attached to an effect accepts 2 formats:
- A single trigger, represented as a string or object.
- A full [Trigger Coordinator](#trigger-coordinator) object (see below).

Triggers may be expressed as a string with the name of a trigger OR as an object with the field "Name" matching the corresponding trigger. The object format may be used if the trigger contains fields you wish to modify.

## Trigger List

<details>
  <summary><b>General Triggers (expand)</b></summary>
<br>

**null** | **Invalid**\
No trigger.
- Effects with no trigger are automatically triggered by TempProperties.
- null can be used instead of "null" (the raw null value rather than a string).

**Empty**\
Signifies an empty trigger.
- Useful to prevent an effect with no trigger from being automatically triggered by TempProperties.
- Null is preferred otherwise.

**Setup | Init | Drop**\
Triggers when dropping into the level.
- Can restrict to "Host" or "Client" by adding them to the name.
- Triggers even if the property cannot receive triggers normally.

**Key | Key Down**\
Triggers when the specified key is pressed.
- Specify the key or config bind (1-4) at the end of the name. Config binds are preferred to allow players to adjust the keybind.
  - E.g. `KeyConfig1`, `KeyV`.

**Key Up**\
Triggers when the specified key is released.
- Specify the key or config bind (1-4) at the end of the name. Config binds are preferred to allow players to adjust the keybind.
  - E.g. `KeyUpConfig2`, `KeyUpB`.
- Held keys are also released when the weapon is holstered.

**Reference**\
Triggers when the referenced property invokes a callback event.
- Can use the format "Reference[ID]" to specify the property's ID in the name.
    - e.g. "ReferenceSomeID".
- [Has expanded fields.](#reference-triggers)

**Mod Sync**\
When triggered by a sub-trigger, applies an amount equal to the number of stacks on the referenced Mod effect.
- Useful if you need one effect to depend on another's stacks. For instance, triggering an Explosive on kill only if 50 stacks have been accumulated on a separate ShotMod that was triggered on hits.
- Can use the format "[ID]Sync[Activate]" to specify the trigger and referenced ID in its name (e.g. "GrowthSyncKill").
- [Has expanded fields.](#mod-sync-triggers)
</details>
<br>

<details>
  <summary><b>Attack Triggers (expand)</b></summary>
<br>

**Start Firing [Gun]**\
Triggers when the user starts firing, before the first shot fires.
- On burst guns, triggers at the start of a burst.
- On semi-auto guns, triggers before each shot.

**End Firing | Stop Firing [Gun]**\
Triggers when the user stops firing, after the last shot fires.
- On burst guns, triggers at the end of a burst.
- On semi-auto guns, triggers after each shot.

**Pre Fire | Pre Shot | Pre Swing**\
Triggers before a shot is fired or at the start of a melee swing.

**Fire | Shot | Swing**\
Triggers after a shot is fired or at the end of a melee swing.

**Charge Start**\
Triggers when the weapon starts charging.

**Charge End**\
Triggers when the weapon stops charging, applying an activation for the corresponding charge strength.
- [Inherits Charge fields.](#charge--charge-landed-triggers)

**Charge Swing [Melee]**\
Triggers when a melee swings, applying an activation for the corresponding charge strength. Similar to Charge End, but will not trigger if canceled.
- [Inherits Charge fields.](#charge--charge-landed-triggers)
</details>
<br>

<details>
  <summary><b>Damage/Shot Triggers (expand)</b></summary>
<br>

**Pre Hit**\
Triggers before damage is dealt to a target.
- [Damage Type Trigger](#damage-type-triggers)

**Hit**\
Triggers after damage is dealt to a target.
- [Damage Type Trigger](#damage-type-triggers)

**Hit Taken**\
Triggers after the user takes damage.
- [Player Damage Type Trigger](#player-damage-type-triggers)

**Miss**\
Triggers after failing to land hits.
- [Damage Type Trigger](#damage-type-triggers)
- [Has expanded fields.](#miss-triggers)

**Bullet Landed | Melee Landed**\
Triggers when a bullet or melee hits anything.
- Inherits MaxPerShot from Damage Type Triggers.
- Can restrict to terrain only by using **Bullet Landed Terrain**.

**Shrapnel Landed**\
Triggers when a shrapnel hits anything.
- Inherits MaxPerShot from Damage Type Triggers.
- Can restrict to terrain only by using **Shrapnel Landed Terrain**.

**Charge Landed**\
Triggers when a melee hits anything, applying an activation for the corresponding charge strength.
- [Inherits Charge fields.](#charge--charge-landed-triggers)
- Can restrict to terrain only by using **Charge Landed Terrain**.

**Damage**\
Triggers after damage is dealt to a target, applying an activation for each damage dealt.
- [Damage Type Trigger](#damage-type-triggers)
- [Has expanded fields.](#damage-triggers)

**Damage Taken**\
Triggers after the user takes damage, applying an activation for each damage taken.
- [Player Damage Type Trigger](#player-damage-type-triggers)
- [Has expanded fields.](#damage-taken-triggers)

**Charge**\
Triggers after damage is dealt to a target, applying an activation for the corresponding charge strength.
- [Damage Type Trigger](#damage-type-triggers)
- [Has expanded fields.](#charge--charge-landed-triggers)

**Backstab**\
Triggers after damage is dealt to a target, applying an activation for the corresponding backstab bonus.
- [Damage Type Trigger](#damage-type-triggers)
- [Has expanded fields. (identical to Charge).](#charge--charge-landed-triggers)

**Stagger**\
Triggers after staggering an enemy.
- [Damage Type Trigger](#damage-type-triggers)
- [Has expanded fields.](#stagger-triggers)

**Kill**\
Triggers after killing an enemy.
- [Damage Type Trigger](#damage-type-triggers)
- [Has expanded fields.](#kill-triggers)

**Per Target**\
Stores triggers that occur per-target, applying all accrued triggers to a particular target when the second trigger occurs on them.
- Similar to normal Activate and Apply, but allows triggering the effect to the particular target it Applied on instead of on all enemies Activate has ran on.
- Can use the format "Per[Activate]On[Apply]" to specify its triggers in its name (e.g. "PerHitOnKill").
- [Has expanded fields.](#per-target-triggers)

</details>
<br>

<details>
  <summary><b>Weapon State Triggers (expand)</b></summary>
<br>

**Aim | Zoom In**\
Triggers when entering aim down sights.

**Aim End | Zoom Out**\
Triggers when exiting aim down sights.

**Wield**\
Triggers when swapping to the weapon.

**Unwield**\
Triggers when swapping off the weapon.

**Reload Start**\
Triggers when a reload is started.

**Reload**\
Triggers when a reload updates the bullets in the magazine.

**Clip | Mag**\
Triggers whenever the weapon's magazine changes, applying activations depending on the current amount of shots in the mag.
- [Has expanded fields.](#clip-triggers)

**Sentry**\
Triggers when the sentry is deployed.
- Only usable by held sentries.

**Sentry Pickup | Sentry Held**\
Triggers when the sentry is picked up.
- Only usable by held sentries.
</details>
<br>

<details>
  <summary><b>Player State Triggers (expand)</b></summary>
<br>

**Health**\
Triggers whenever the user's health changes, applying activations depending on the current health.
- [Has expanded fields.](#health--infection--stamina-triggers)

**Stamina**\
Triggers whenever the user's infection changes, applying activations depending on the current infection.
- [Has expanded fields.](#health--infection--stamina-triggers)

**Infection**\
Triggers whenever the user's stamina changes, applying activations depending on the current stamina.
- [Has expanded fields.](#health--infection--stamina-triggers)

**In Combat**\
Triggers whenever the user enters combat.

**Out of Combat**\
Triggers whenever the user leaves combat.
</details>
<br>

<details>
  <summary><b>Movement Triggers (expand)</b></summary>
<br>

**Stand | Walk**\
Triggers when standing/walking.

**Stand End | Walk End**\
Triggers when standing/walking ends.

**Crouch**\
Triggers when entering crouch.

**Crouch End | Uncrouch**\
Triggers when leaving crouch.

**Sprint | Run**\
Triggers when sprinting starts.

**Sprint End | Run End**\
Triggers when sprinting ends, including by jumps.

**Jump**\
Triggers when jumping or falling.

**Jump End**\
Triggers when landing.
</details>

## Base Fields

All triggers have the "Amount" field:

**Amount**\
The amount of activations to apply when triggered.
- Alt. Names: TriggerAmount
- Type: float
- Default: 1

## Hit Triggers

List of triggers that are applicable for Effects that require hitting a living target.
- Empty
- Pre Hit
- Hit
- Damage
- Charge
- Backstab
- Stagger
- Per Target

## Clip Triggers

0 amount triggers are included if the effect with this trigger has a StackType of Override/None.

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**AmountAtMin**\
The activation amount when at ClipMin. Multiplies with Amount.
- Alt. Names: TriggerAmountAtMin
- Type: float
- Default: 1

**AmountAtMax**\
The activation amount when at ClipMax. Multiplies with Amount.
- Alt. Names: TriggerAmountAtMax
- Type: float
- Default: 1

**ClipMin**\
The number of shots in the magazine at which AmountAtMin applies.
- Type: int
- Default: 0

**ClipMax**\
The number of shots in the magazine at which AmountAtMax applies. Prioritized over ClipMin.
- Type: int
- Default: 1

**ClipMinRel**\
Overrides ClipMin if at least 0. The fraction of ammo in the magazine at which AmountAtMin applies. 
- Type: float
- Default: -1

**ClipMaxRel**\
Overrides ClipMax if at least 0. The fraction of ammo in the magazine at which AmountAtMax applies. Prioritized over ClipMinRel.
- Type: float
- Default: -1

**Exponent**\
The exponent used when interpolating the amount from AmountAtMin to AmountAtMax.
- Type: float
- Default: 1

**FlipExponent**\
Flips the exponent curve applied to interpolation. Useful if AmountAtMin is greater than AmountAtMax. Specifically, this changes the value used in interpolation from `(Clip - ClipMin)^Exponent` to `(ClipMax - Clip)^Exponent`.
- Alt. Names: Flip
- Type: bool
- Default: false
</details>

## Health & Infection & Stamina Triggers

0 amount triggers are included if the effect with this trigger has a StackType of Override/None.

Each trigger functions identically, but uses the corresponding name for MinRel/MaxRel fields.

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**AmountAtMin**\
The activation amount when at MinRel. Multiplies with Amount.
- Alt. Names: TriggerAmountAtMin
- Type: float
- Default: 1

**AmountAtMax**\
The activation amount when at MaxRel. Multiplies with Amount.
- Alt. Names: TriggerAmountAtMax
- Type: float
- Default: 1

**HealthMinRel | InfectionMinRel | StaminaMinRel**\
The fraction of health at or below which AmountAtMin applies.
- Alt. Names: HealthMin | InfectionMin | StaminaMax
- Type: float
- Default: 0

**HealthMaxRel | InfectionMaxRel | StaminaMaxRel**\
The fraction of health at or above which AmountAtMax applies. Prioritized over HealthMinRel.
- Alt. Names: HealthMax | InfectionMax | StaminaMax
- Type: float
- Default: 1

**Exponent**\
The exponent used when interpolating the amount from AmountAtMin to AmountAtMax.
- Type: float
- Default: 1

**FlipExponent**\
Flips the exponent curve applied to interpolation. Useful if AmountAtMin is greater than AmountAtMax. Specifically, this changes the value used in interpolation from `(Value - MinRel)^Exponent` to `(MaxRel - Value)^Exponent`.
- Alt. Names: Flip
- Type: bool
- Default: false

**AllowBeyondBounds**\
Allows the trigger to occur if the current value is below MinRel or above MaxRel.
- Type: bool
- Default: true
</details>

## Reference Triggers

Not to be confused with the property. Triggers when the referenced property invokes a callback event. Check a particular property's wiki page to see if it has any. Can use the format "Reference[ID]" to specify the property's ID in the name, or set it using the ID field.

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**ID**\
The unique ID to reference.
- Type: int | string
- Default: 0

**Callback**\
The callback event to trigger from. Uses the property's default callback if unspecified.
- Type: string
- Default: ""
</details>

## Mod Sync Triggers

Triggers when the inner trigger occurs, applying an amount equal to the stored stacks on the referenced Mod. To define triggers in the object format, use the name "Mod Sync". To define triggers in the name format, use "[ID] Sync [Apply]", such as "Growth Sync Kill".

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**Activate**\
The inner trigger that causes this trigger to occur. If the synced Mod requires a target, e.g. "ShotModPerTarget", this trigger must be a [Hit Trigger](#hit-triggers) or Kill.
- Alt. Names: Trigger
- Type: Trigger

**ID**\
The unique ID to reference. Must reference a valid Mod.
- Alt. Names: ReferenceID
- Type: int | string
  - Valid Mods: Armor Shred, Fire Rate Mod, Recoil Mod, Reload Mod, Shot Mod, Shot Mod Debuff, Shot Mod Per Target, Speed Mod, Spread Mod
- Default: 0

**Cap**\
The maximum amount of activations to apply. Ignored if 0 or less.
- Type: float
- Default: 0

**Threshold**\
The minimum amount of activations required to apply them.
- Type: float
- Default: 0

**ApplyAboveThreshold**\
Reduces the applied amount by Threshold.
- Type: bool
- Default: false

**OverrideAmount**\
Forces the total applied amount to be Amount.
- Alt. Names: ApplyOverrideAmount, ApplyAmount
- Type: bool
- Default: false
</details>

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

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**MinBackstabRequired**\
The minimum backstab bonus needed for the trigger to register a hit.
- Alt. Names: MinBackstab
- Type: float
- Default: 0

**MaxBackstabRequired**\
The maximum backstab bonus allowed for the trigger to register a hit.
- Alt. Names: MaxBackstab
- Type: float
- Default: 1

**UniqueThreshold**\
The number of activations the trigger must accrue on at least one unique target before it allows an activation to apply. *Does not apply to Kill.
- Type: float
- Default: 0

**UniqueCap**\
The maximum number of activations the trigger can accrue on a unique target before it no longer allows an activation to apply. Ignored if 0 or less. *Does not apply to Kill.
- Type: float
- Default: 0

**UniqueConsumeOnTrigger**\
When a trigger occurs, decrease the accrued activations per target by UniqueThreshold.
- Alt. Names: UniqueDecreaseOnTrigger
- Type: bool
- Default: true

**MaxPerShot**\
The maximum number of hits from a single bullet/melee/explosion/DOT that will activate the trigger. UniqueThreshold will stop counting once this limit is reached. Ignored if 0.
- Type: int
- Default: 0
</details>

## Miss Triggers

Triggers after failing to land hits. Damage types specify the type of hit needed to avoid a miss. If a Bullet or Explosive damage type is used, it only checks attacks from that source. Projectiles check for a miss when they disappear.

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**RequiredHits**\
The minimum number of hits required to avoid a miss.
- Type: int
- Default: 1
</details>

## Damage Triggers

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**Cap**\
The maximum amount of damage a single trigger will accept (activations are clamped to the Cap). Ignored if 0 or less.

- Type: float
- Default: 0

**ClampToHealth**\
Clamps damage to the max health of the target.
- Alt. Names: Clamp
- Type: bool
- Default: true

**IgnoreInnateMod**\
Ignores modifiers applied to damage by boosters and GtfXP (damage triggers only).
- Alt. Names: IgnoreInnateMods, IgnoreXpMods, IgnoreXpMod
- Type: bool
- Default: false
</details>

## Charge & Charge Landed Triggers

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**Min**\
The modifier applied to amount when at MinRequired charge.
- Type: float
- Default: 0

**Max**\
The modifier applied to amount when at MaxRequired charge.
- Type: float
- Default: 1

**Exponent**\
The exponent used in calculations between MinRequired and MaxRequired charge.
- Type: float
- Default: 3

**MinRequired**\
The minimum amount of charge that will apply an activation.
- Alt. Names: MinReq
- Type: float
- Default: 0

**MaxRequired**\
The maximum amount of charge that will apply an activation.
- Alt. Names: MaxReq
- Type: float
- Default: 1
</details>

## Stagger Triggers

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**MaxDelay**\
The maximum allowed delay in seconds between hitting the enemy and it staggering.
- Alt. Names: Delay
- Type: float
- Default: 0.5

**RequireLastHit**\
Requires the parent weapon to have your last hit on the target.
- Alt. Names: LastHit
- Type: bool
- Default: true

**IncludeLimbBreak**\
Includes limb breaks as a stagger.
- Alt. Names: LimbBreak
- Type: bool
- Default: true

## Kill Triggers

**MaxDelay**\
The maximum allowed delay in seconds between hitting the enemy and it dying.
- Alt. Names: Delay
- Type: float
- Default: 0.5

**RequireLastHit**\
Requires the parent weapon to have your last hit on the target.
- Alt. Names: LastHit
- Type: bool
- Default: true
</details>

## Per Target Triggers

Unlike other triggers, holds two triggers - one to store activations per target and another to determine when to apply to that target. Stored activations are applied as a single batch: `Amount * stored activations`. To define triggers in the object format, use the name "Per Target". To define triggers in the name format, use "Per [Activate] On [Apply]", such as "Per Hit On Kill".

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**Activate**\
The trigger that stores effect activations.
- Alt. Names: Store
- Type: Trigger
- Valid Triggers: [Hit Triggers](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger#hit-triggers)

**Apply**\
The trigger that applies stored effect activations.
- Type: Trigger
- Valid Triggers: [Hit Triggers](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger#hit-triggers), Kill

**Cancel**\
The trigger that resets stored effect activations.
- Alt. Names: Reset
- Type: Trigger
- Valid Triggers: [Hit Triggers](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger#hit-triggers)

**Cap**\
The maximum Amount that can be applied at once. Ignored if 0.
- Type: float
- Default: 0

**Threshold**\
The minimum Amount that must be accrued before it can be applied.
- Type: float
- Default: 0

**ActivateScaleWithFalloff**\
Scales stored activation amounts by the falloff of the hit.
- Type: bool
- Default: false

**ApplyAboveThreshold**\
Reduces stored amount by Threshold when applied.
- Type: bool
- Default: false

**OverrideAmount**\
Forces the total applied amount to be Amount.
- Alt. Names: ApplyOverrideAmount, ApplyAmount
- Type: bool
- Default: false
</details>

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

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**Cap**\
The maximum amount of damage a single trigger will accept (activations are clamped to the Cap). Ignored if 0 or less.

- Type: float
- Default: 0
</details>

# Trigger Coordinator

The Trigger Coordinator object allows for greater customization beyond a single trigger. You may specify multiple different triggers for an effect, specify triggers to reset the effect, and more.

## Trigger Holders

The separate categories triggers can be used in. Each inherits the common Trigger Holder fields (see below).

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**Activate**\
The trigger(s) that store and apply effect activations. Must have at least one trigger.
- Alt. Names: Triggers, Trigger
- Type: List[Trigger] | Trigger

**Reset**\
The trigger(s) that reset the effect and clears stored activations.
- Type: List[Trigger] | Trigger
</details>

## Trigger Holder Fields

The fields for any given Holder category (Activate, Reset). Specify a category by prefixing it on the field name, e.g. ResetChance. Fields without a prefix default to Activate.

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**Apply**\
The trigger(s) that apply stored effect activations. If empty, the activations apply immediately.
- Type: List[Trigger] | Trigger

**Cancel**\
The trigger(s) that reset stored effect activations.
- Type: List[Trigger] | Trigger

**Chance**\
The chance for triggers to occur. Does not cause a Cooldown if the chance failed.

- Type: float
- Default: 1

**Cap**\
The maximum number of stored triggers. Any activations past the cap are ignored. Ignored if 0.

- Type: float
- Default: 0

**Threshold**\
The minimum number of stored triggers that must be accrued before they can be applied.

- Type: float
- Default: 0

**Cooldown**\
After an Activate trigger occurs, the length of time in seconds before any activations can occur again.

- Type: float
- Default: 0

**CooldownThreshold**\
The number of stored triggers that must be accrued before Cooldown applies.
- Type: float
- Default: 0

**ResetDelay**\
Delay in seconds after the last activation before stored triggers are cleared and triggers are reset. Ignored if 0. *Activate must specify ActivateResetDelay for this field.
- Type: float
- Default: 0

**ConsumeThreshold**\
When Threshold is reached, decrease the tracked activations by Threshold. Stored activations are not affected.
- Type: bool
- Default: false

**ThresholdOffset**\
Starts the Threshold with a partial amount of progress on drop.
- Type: float
- Default: 0

**AllowOnce**\
When activations have been Applied, prevents further activations until a Reset occurs.
- Type: bool
- Default: false

**ApplyDelay**\
Delay in seconds after Apply triggers occur before the stored activations are applied. Resets will clear any applications still in the delay. If a list is provided, the stored activations are applied at every delay. *Reset cannot use the list format.
- Alt. Names: Delay
- Type: float | List[float]
- Default: 0

**CancelReduceAmount**\
When a Cancel occurs, reduces stored and tracked activations by the specified amount, removing the most recent first. If 0, clears all activations.
- Type: float
- Default: 0

**CancelApplyDelay**\
When a Cancel occurs, clears any delayed applications.
- Alt. Names: CancelDelay
- Type: bool
- Default: false
</details>

## Trigger Coordinator Fields

Additional fields stored exclusively on the Trigger Coordinator.

<details>
  <summary><b>Fields (expand)</b></summary>
<br>

**CooldownOnApply**\
After an Apply trigger occurs, the Cooldown applied to Activate.
- Type: float
- Default: 0

**CooldownOnApplyThreshold**\
The number of Apply triggers that must occur before CooldownOnApply applies. Unlike other thresholds, is not dependent on total stored triggers and only increments by 1 with every application.
- Type: int
- Default: 1

**ApplyAboveThreshold**\
Only applies the stored activations that were stored when or after Threshold was reached. The most recent triggers are prioritized.
- Type: bool
- Default: false

**ApplyOverrideAmount**\
Forces the total applied amount to match this value. Ignored if 0 or less. Uses most recently stored activations until the override amount is reached; underflow or overflow are fixed by modifying the oldest trigger.
- Alt. Names: ApplyAmount
- Type: float
- Default: 0

**ResetPreviousOnly**\
Reset triggers only reset previous activations, allowing newly accumulated triggers to apply. Accumulated triggers are cleared if they fail to apply.

- Alt. Names: ResetPrevious
- Type: bool
- Default: false
</details>
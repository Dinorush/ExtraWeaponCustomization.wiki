# Quickstart Guide

If you have not worked with datablocks, plugins that use the Custom folder, or simply want some examples, [click here!](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Quickstart-&-Examples)

# Custom Files

ExtraWeaponCustomization allows rundown developers to modify their guns, sentries, and melees with several properties. Although there is no distinction in the the custom JSON files, the properties are broadly separated into two categories:

- Effects: Usually activated by a trigger, can have multiple of the same type on the same weapon.
- Traits: Modify the innate behavior of a weapon. Only one of each type can be active at a time.

If no custom files exist, EWC will generate a template file in your datablock path that contains one of every possibly property with all fields listed. The structure is:

- [List[Object]]: A list of custom weapon data objects.
  - [Object]
    - `MeleeArchetypeID` [int]: ID of the Melee Archetype datablock to modify.
    - `ArchetypeID` [int]: ID of the Archetype datablock to modify.
    - `Name` [string]: Solely exists to help organize the file. Has no other use.
    - `DebuffIDs` [int | string | List]: Debuff IDs that apply to this weapon. Always includes 0 (the default).
    - `Properties` [List[Object]]: A list of property objects.
      - [Object]
        - `Name` [string]: Name of the property to add.
        - `ID` [int | string]: Optional unique identifier for use with Reference Property. 
        - Additional fields may be modified, depending on the property.
      - OR [int | string]
        - Implicitly creates a Reference Property with the given ID.
    - `HeldSentryProperties` [List[Object]]: Identical to `Properties`, but only applies on sentries currently in the player's inventory.

Although the template and this wiki use the original names of properties and their fields, they are space- and case-insensitive (excluding IDs).

You may create any number of JSON files within the ExtraWeaponCustomization folder with any name you want. Additionally, on-the-fly edits are supported - you do not need to reboot or even swap off/on the weapon.

The following is a list of the properties. For additional documentation on these and their fields, see their individual pages.

# Effects
### [Accelerate \[Gun\]](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Accelerate-%5BGun%5D)
Fire rate and/or damage changes with continuous fire.
### [Action Lock](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/ActionLock-%5BPlayer%5D)
Prevents performing certain actions while active.
### [Ammo Mod](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/AmmoMod)
Modifies the magazine/reserve ammo counts.
### [Ammo Regen \[Gun\]](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/AmmoRegen-%5BGun%5D)
Continually modifies magazine/reserve ammo counts.
### [Armor Mod](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/ArmorMod)
Applies a damage reduction modifier.
### [Armor Shred](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/ArmorShred)
Applies a global armor reduction to shots/melees unique to each target. [Hit Triggers]
### [Auto Pickup \[Sentry\]](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/AutoPickup-%5BSentry%5D)
Picks up the sentry.
### [Bio Ping](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/BioPing)
Damaging an enemy applies a Bio Tracker ping.
### [Charge Speed Mod](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/ChargeSpeedMod)
Applies a charge speed modifier.
### [Damage Over Time](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/DamageOverTime)
Applies a damage over time effect. [Hit Triggers]
### [Explosive](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Explosive)
Causes explosions where bullets land.
### [Fire Rate Mod](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/FireRateMod)
Applies a fire rate modifier.
### [Fire Shot](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/FireShot)
Fires shots at offsets.
### [Foam](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Foam)
Applies foam where bullets land. [Landed, Hit Triggers]
### [Force Fire \[Player\]](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/ForceFire-%5BPlayer%5D)
Forces the weapon to fire.
### [Health Mod](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/HealthMod)
Modifies the user's health.
### [Health Shot Mod](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/HealthShotMod)
Applies a modifier to shots/melees depending on the user's current health.
### [Infection Mod](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/InfectionMod)
Modifies the user's infection.
### [Noise](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Noise)
Creates detectable noise where triggers occur.
### [Push](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Push)
Pushes the user in a direction.
### [Recoil Mod \[Player\]](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/RecoilMod-%5BPlayer%5D)
Applies a recoil modifier.
### [Reference Trigger](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/ReferenceTrigger)
Sends Apply and Reset triggers to other properties.
### [Reload Mod \[Gun\]](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/ReloadMod-%5BGun%5D)
Applies a reload speed modifier.
### [Shot Mod](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/ShotMod)
Applies a stat modifier to shots/melees.
### [Shot Mod Debuff](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/ShotModDebuff)
Applies a global stat modifier to shots/melees unique to each target. [Hit Triggers]
### [Shot Mod Per Target](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/ShotModPerTarget)
Applies a stat modifier to shots/melees unique to each target. [Hit Triggers]
### [Shrapnel](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Shrapnel)
Causes bullets to fire out from where bullets land.
### [Speed Mod](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/SpeedMod)
Applies a modifier to the user's movement speed.
### [Spread Mod](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/SpreadMod)
Applies a spread modifier.
### [Stamina Mod](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/StaminaMod)
Modifies the user's stamina.
### [Temp Properties](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/TempProperties)
Temporarily adds another set of properties.
### [Trigger](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger)
Object used to control when effects occur.
### [Stack Type](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/StackType)
Enum for determining effect stacking behavior on modifiers.

# Traits
### [Ammo Cap \[Gun\]](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/AmmoCap-%5BGun%5D)
Adjust the value used to calculate ammopack refills and starting ammo.
### [Armor Pierce](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/ArmorPierce)
Pierces armor or modifies direct damage dealt to armor.
### [Auto Aim \[Player\]](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/AutoAim-%5BPlayer%5D)
Automatically fire toward targets.
### [Auto Trigger \[Player\]](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/AutoTrigger-%5BPlayer%5D)
Hold the trigger to fire.
### [Backstab Multi](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/BackstabMulti)
Applies a multiplier to backstab damage.
### [Charge Exponent \[Melee\]](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/ChargeExponent-%5BMelee%5D)
Modifies the exponent applied to melee charge attacks.
### [Data Swap \[Gun\]](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/DataSwap-%5BGun%5D)
Toggles archetype and audio on a trigger.
### [EMP Immunity](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/EMPImmunity)
Makes the gear immune to ExtraEnemyCustomization EMP effects.
### [Enforce Fire Rate \[Player\]](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/EnforceFireRate-%5BPlayer%5D)
Fires more bullets per frame to match the exact fire rate.
### [Hitmarker Cooldown \[Player\]](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/HitmarkerCooldown-%5BPlayer%5D)
Sets a cooldown on how frequently the weapon can generate hitmarkers.
### [Hold Burst \[Player\]](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/HoldBurst-%5BPlayer%5D)
Releasing the trigger ends a burst early.
### [Multi Shot \[Gun\]](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/MultiShot-%5BGun%5D)
Fires additional bullets per shot at given offsets.
### [Pierce Multi](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/PierceMulti)
Applies a damage multiplier with each enemy pierced.
### [Projectile](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Projectile)
Fires a projectile instead of a hitscan bullet.
### [Reserve Clip \[Gun\]](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/ReserveClip-%5BGun%5D)
Combines reserve ammo with the magazine.
### [Silence \[Gun\]](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Silence-%5BGun%5D)
Modifies the stealth properties for firing.
### [Thick Bullet](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/ThickBullet)
Gives bullets a bigger entity hitbox.
### [Tumor Multi](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/TumorMulti)
Applies a multiplier to tumor damage.
### [Wall Pierce](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/WallPierce)
Bullets can damage enemies through walls.

# Misc

### [Reference Property](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/ReferenceProperty)
References another property on the same object by its unique ID.

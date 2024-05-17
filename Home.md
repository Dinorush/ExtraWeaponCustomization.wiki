ExtraWeaponCustomization allows rundown developers to modify their guns with several options. Although there is no distinction in the the custom JSON files, the properties are broadly separated into two categories:

- Effects: Trigger on a condition, can have multiple of the same type on the same weapon.
- Traits: Modify the innate behavior of a weapon. Can only have one of each.

Upon launch, EWC will generate a template file in your datablock path that contains one of every possibly property with all settings listed. The structure is:

- [List[Object]]: A list of custom weapon data objects.
  - [Object]
    - `ArchetypeID` [int]: ID of the Archetype datablock to modify.
    - `Name` [string]: Solely exists to help organize the file. Has no other use.
    - `Properties` [List[Property]]: A list of property objects.
      - [Object]
        - `Name` [string]: Name of the property to add.
        - Additional fields may be modified, depending on the property.

The following is a list of the properties. For additional documentation on these and their fields, see their individual pages.

# Effects
### AmmoMod
Modifies the magazine/reserve ammo counts.
### DamageMod
Applies a damage modifier.
### DamageModPerTarget
Applies a damage modifier unique to each target. [Hits only]
### DamageOverTime
Applies a damage over time effect. [Hits only]
### FireRateMod
Applies a fire rate modifier. [Automatic weapons only]

# Traits
### Ammopack Refill
Specify the % of reserves ammopacks refill.
### Auto Aim
Automatically fire toward targets.
### Auto Burst
Hold the trigger to fire. [Burst weapons only]
### Enforce Fire Rate
Increases damage/ammo cost when FPS is lower than fire rate. [Automatic weapons only]
### Explosive
Causes explosions where bullets land.
### Fire Rate Acceleration
Fire rate changes as the trigger is held. [Automatic weapons only]
### Hold Burst
Releasing the trigger ends a burst early. [Burst weapons only]
### Reserve Clip
Combines reserve ammo with the magazine.
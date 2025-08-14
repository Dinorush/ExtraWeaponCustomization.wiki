This page details how to use ExtraWeaponCustomization from ground zero. Feel free to skip past sections you already know.

# Setting up the Datablocks

Before using EWC, you first need datablocks for MTFO to create the Custom folder. You can get these by modifying the MTFO config to dump them (under Developer Settings):

![image](https://github.com/user-attachments/assets/107a31b8-22f9-4aca-aae9-7d5e4e6b8cd7)

Boot the game once to dump the datablocks to `BepInEx/GameData-Dump/[Revision Number]`. Alternatively, you can copy them from another source, such as an existing mod on Thunderstore. Once obtained, place some or all of them under `plugins/[Some Folder Name]` or `GameData/[Some Folder Name]`. For EWC, you only need at least one, so just take the ones you need. Once the game data is dumped, you can revert the MTFO config if you want.

# Setting up the `Custom/ExtraWeaponCustomization` Folder

Have EWC installed and boot the game (regardless of whether you already had it for Setting up the Datablocks). This will generate `Template.json` under a subfolder of your datablocks, e.g. `BepInEx/plugins/[Some Folder Name]/Custom/ExtraWeaponCustomization/`. You may create the folder path yourself - the template can be recreated at any time by changing the ExtraWeaponCustomization config and booting the game OR changing the config while the game is running:

![image](https://github.com/user-attachments/assets/d4f6dfbe-4b14-4c32-b234-eddfc628a4d6)

DO NOT put your weapon stuff inside the template! Instead, you should create your own `.json` files inside this folder. You can name them whatever you want and even put them inside subfolders, e.g. `.../ExtraWeaponCustomization/Primaries/CustomGunOne.json`.

# Your First Custom Weapon Block

Now that you have the `ExtraWeaponCustomization` folder set up, you need to create a `.json` file. Name it whatever you like. The format EWC reads from these files is specified in the [homepage](https://github.com/Dinorush/ExtraWeaponCustomization/wiki). For now, let's proceed with a simple example: allowing the Carbine to repeatedly fire without letting go of the trigger using the AutoTrigger property. Inside your `.json` file, paste this in:

```json
[
  {
    "ArchetypeID": 18,
    "Name": "Carbine",
    "Properties": [
      {
        "Name": "AutoTrigger"
      }
    ]
  }
]
```

Let's step through what this is doing:
1. The file begins with a list `[]`. Each file can contain multiple different custom weapon blocks. This example only has one.
2. Inside the custom weapon block, the ArchetypeID tells EWC which weapon archetype to apply the properties to. Note that you may not have duplicate ArchetypeIDs across blocks! The Name is just for organization and doesn't actually do anything.
3. The Properties list defines all the custom properties you want to put on the weapon. In this example, there is only a single one: the trait "AutoTrigger". This removes the semi-automatic trigger pull behavior from the weapon. Note that all property names and fields are case- and space-insensitive, so `"name": "auto trigger"` would work fine too.

Your Carbine now can be fired without needing to repeatedly press the trigger!

_When you modify these files, you don't need to reboot the game, use MTFO's hot reload, or even re-equip the weapon. Saving the file will immediately apply the changes._

# Properties with Fields

In the last example, you used the AutoTrigger property. This is one of few properties that have no fields and can't be customized any further. Many other properties, however, offer several fields you can modify. In this example, we'll modify the previous block to add a DamageOverTime effect that contains many fields:

```json
[
  {
    "ArchetypeID": 18,
    "Name": "Carbine",
    "Properties": [
      {
        "Name": "AutoTrigger"
      },
      {
        "Name": "DamageOverTime",
        "TotalDamage": 2,
        "PrecisionDamageMulti": 0.7413,
        "StaggerDamageMulti": 0.5,
        "Duration": 2,
        "TickRate": 3
      }
    ]
  }
]
```

This DamageOverTime property causes each hit to deal additional damage to the target over time - be it enemy, player, or padlock. It is affected by the damage dropoff of the weapon as well. This example modifies the property to:
* Deal 2 damage total.
* Have a 0.7413x precision modifier (matching the Carbine's precision).
* Have a 0.5x stagger multiplier (less than the Carbine's)
* Deal its damage over 2 seconds following the hit.
* Apply damage ticks 3 times per second.

DamageOverTime has plenty of other fields this example doesn't modify. Any fields you don't specify are set to their defaults. You can find all the fields, their defaults, and their details on the wiki page for the property, e.g. [DamageOverTime's](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/DamageOverTime). The auto-generated template properties also contain every field and their default values.

# Properties with Triggers

All Effects - and some Traits - have a Trigger field which specifies when the property applies. In the previous example, we used the DamageOverTime property which uses the Hit trigger by default. The full list of triggers is listed on the [wiki page](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger). Normally, a single trigger can be specified with the name alone. In this example, we'll add a DataSwap with the full trigger coordinator object for a little bit more customization.

```json
[
  {
    "ArchetypeID": 18,
    "Name": "Carbine",
    "Properties": [
      {
        "Name": "AutoTrigger"
      },
      {
        "Name": "DamageOverTime",
        "TotalDamage": 2,
        "PrecisionDamageMulti": 0.7413,
        "StaggerDamageMulti": 0.5,
        "Duration": 2,
        "TickRate": 3
      },
      {
        "Name": "DataSwap",
        "ArchID": 25,
        "AudioID": 34,
        "Duration": 999,
        "Trigger": {
          "Activate": "Aim",
          "Reset": "AimEnd"
        }
      }
    ]
  }
]
```

The DataSwap property temporarily changes the archetype or audio of the weapon to another. This example swaps the Carbine archetype and audio to the DMR when aiming, acting as an alternate fire mode. Here, we specify two properties on the Trigger Coordinator object:
* Activate: This is the trigger that activates the DataSwap. Set to Aim, which happens whenever you start aiming.
* Reset: This is the trigger that forcibly ends the DataSwap. Set to AimEnd, which happens whenever you stop aiming.

This concludes most of what you need to know to make your own custom weapon blocks!

The following sections will detail examples from things I've done.

# Examples

### Customizing Damage Type Triggers

Triggers tied to hitting or damaging targets may often be restricted to certain types of hits. The different types can be seen on [the wiki page](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger#damage-type-triggers). These types can be specified by adding them to the trigger name. The pipe character '|' can also be used to specify alternative types as well.
```json
"Properties": [
  {
    "Name": "ShotMod",
    "Mod": 1.1,
    "Cap": 2.0,
    "StackType": "Add",
    "Duration": 9999,
    "Trigger": {
      "Activate": "HitWeakspotEnemy",
      "Reset": "HitBodyEnemy|Player"
    }
  }
]
```
This example grants +10% damage, up to +100%, for each consecutive weakspot hit. Landing a non-weakspot hit OR a player hit, however, resets the bonus.

_Types are not ordered, so "Weakspot Hit Enemy" and "enemybodyhit" are also valid._

### Using Trigger Objects (Charge Trigger)

Some triggers have fields that can be customized. We can't modify these in the name, so we have to use full trigger objects. To do so, use brackets `{}` in place of a trigger name, then specify the name with `"Name": "SomeTriggerName"` like you would for a property. This example shows a customized ChargeLanded trigger, which triggers when hitting anything with melee and scales the effect by the melee charge.

```json
"Properties": [
  {
    "Name": "Explosive",
    "MaxDamage": 10,
    "MinDamage": 1,
    "InnerRadius": 1.5,
    "Radius": 3,
    "PrecisionDamageMulti": 0.8,
    "StaggerDamageMulti": 1,
    "DamageOwner": false,
    "DamageFriendly": false,
    "SoundID": "FragGrenadeExplode",
    "Trigger": {
      "Name": "ChargeLanded",
      "Min": 0.125,
      "MinRequired": 0.5
    }
  }
]
```

The MinRequired only allows the effect to trigger if the melee has at least 50% charge. The Min field, on the other hand, specifies how many times the trigger is activated at the MinRequired charge - i.e. 50% charge applies the explosion at 12.5% damage. The unspecified defaults scale the damage up to 100% at 100% charge, applying an exponent of 3 to the curve.

### Diminishing Return Shotguns

One of the biggest problems with balancing shotguns is balancing them for both smaller and larger enemies. Against smaller enemies, more pellets end up missing, so increasing their efficiency against smalls causes them to be overtuned for large targets. This example uses ShotModPerTarget to reduce the damage dealt with each pellet hit, thereby giving diminishing returns for hitting every pellet on target. If you also increase the base damage of the shotgun to match, your shotgun will be more efficient on partial hits - such as when hitting small targets - without being stronger against large targets!
```json
"Properties": [
  {
    "Name": "ShotModPerTarget",
    "Mod": 0.968,
    "Cap": 0,
    "Duration": 0.01,
    "StackType": "Mult",
    "TriggerType": "Hit"
  }
]
```
This property is designed to deal -20% damage when landing all 15 pellets on the same target. Adjusting this to precise values requires some effort; I use a script to calculate the mod I need.
* -20% @ 10 pellets: 0.95
* -33% @ 10 pellets: 0.907
* -33% @ 32 pellets: 0.973
* -50% @ 32 pellets: 0.95

There are alternative methods to accomplishing this, such as using an additive stack type or applying a non-stacking damage reduction to hits after the first.

### Lock-Required Auto Aim only when Aiming

For some weapons, you may want an AutoAim trait that requires a lock to fire as a balancing mechanism. However, it can feel clunky to be unable to fire on reaction. This example only adds the trait when you aim, allowing hipfire as normal.

```json
"Properties": [
  {
    "Name": "TempProperties",
    "Properties": [
      {
        "Name": "AutoAim",
        "AimActive": true,
        "Angle": 25,
        "Range": 40,
        "LockTime": 0.75,
        "LockDecayTime": 0.75,
        "ResetOnNewTarget": true,
        "StayOnTarget": true,
        "RequireLock": true,
        "TargetMode": "Weakspot",
        "LockWhileEmpty": false
      }
    ],
    "Duration": 9999,
    "Trigger": {
      "Activate": "Aim",
      "Reset": "AimEnd"
    }
  }
]
```

In this example, the Auto Aim takes time to lock onto each individual targets (ResetOnNewTarget) and attempts to stick to them (StayOnTarget), making it more suited for larger targets. You could take it a step further by also adding a Data Swap to change the weapon stats to an archetype better suited for large targets as well.

### Merging Clip with Reserves

The Reserve Clip trait merges the clip (magazine) with reserve ammo, removing the need for reloads. But how do you get the weapon to refill 20% of the new amount with ammopacks - or perhaps, a lesser amount? There are a few ways of doing this, but all involve a little math. We will want to combine Reserve Clip with Ammo Cap and possibly adjust DefaultClipSize in the archetype.

Scenario 1: Refill less than 20%. There are two options: 1. Set CostOfBullet on the weapon based on how much ammo you want the weapon to get per refill, then set DefaultClipSize to account for the remaining capacity. 2. Use Ammo Cap to reduce the ammo gained. This example covers option 2:
```jsonc
// ---- Archetype ----
"DefaultClipSize": 200,
"CostOfBullet": 0.25, // Ammo in PlayerDataBlock set to 200

// ---- EWC ----
"Properties": [
  {
    "Name": "AmmoCap",
    "AmmoCap": 0.125
  },
  {
    "Name": "ReserveClip"
  }
]
```

Here, the CostOfBullet and DefaultClipSize combine to a total capacity of 1000. Normally, the weapon would get 20% of 800 (reserves) per ammopack, but this weapon is intended to have very high capacity. Instead, we use Ammo Cap to modify the reserve value used by ammopacks to 100 (12.5% of 800).

Scenario 2: Refill exactly 20%. Here we will want to use Ammo Cap to increase the ammopack reserve value to exactly match Clip Size + Reserves. You can often adjust the clip size to make the Ammo Cap value easier to math out.

```jsonc
// ---- Archetype ----
"DefaultClipSize": 50,
"CostOfBullet": 4, // Ammo in PlayerDataBlock set to 200

// ---- EWC ----
"Properties": [
  {
    "Name": "AmmoCap",
    "AmmoCap": 2
  },
  {
    "Name": "ReserveClip"
  }
]
```

The clip and reserves combine to 100 bullets. By applying a 2x modifier to ammopacks, which are based on 50 reserves, we get ammo based on 100 reserves instead - exactly matching the combined ammo.

# Complex Examples

### Threshold-based Cooldown Triggers

Pulled from a yet unreleased weapon, but a solid example of expanded triggers. This weapon normally fires single shots slowly, but if you land a hit, it can fire 3 shots in a quick burst if you hit them - recoil is applied only on the last bullet. Furthermore, a miss during this burst consumes no ammo.

```json
"Properties": [
  {
    "Name": "AutoTrigger"
  },
  {
    "Name": "DataSwap",
    "AudioID": 1422,
    "Duration": 0.01,
    "Trigger": {
      "Activate": {
        "Name": "Hit",
        "MaxPerShot": 1
      },
      "Cooldown": 0.5,
      "CooldownThreshold": 2,
      "ActivateResetDelay": 0.5 
    }
  },
  {
    "Name": "FireRateMod",
    "Mod": 7,
    "Duration": 0.01,
    "StackType": "None",
    "Trigger": {
      "Activate": {
        "Name": "Hit",
        "MaxPerShot": 1
      },
      "Cooldown": 0.5,
      "CooldownThreshold": 2,
      "ActivateResetDelay": 0.5 
    }
  },
  {
    "Name": "RecoilMod",
    "Mod": 0,
    "Duration": 0.01,
    "StackType": "None",
    "Trigger": {
      "Activate": {
        "Name": "Hit",
        "MaxPerShot": 1
      },
      "Cooldown": 0.5,
      "CooldownThreshold": 2,
      "ActivateResetDelay": 0.5 
    }
  },
  {
    "Name": "TempProperties",
    "Properties": [
      {
        "Name": "AmmoMod",
        "ClipChange": 1,
        "Trigger": {
          "Activate": "PreFire",
          "Apply": "Fire",
          "Reset": "Hit"
        }
      }
    ],
    "Duration": 0.2,
    "Trigger": "Hit"
  }
]
```

Most of the properties use the same trigger object:
1. Activate & Apply on Hit, once per shot fired
2. Activate twice before incurring a 0.5s cooldown
3. Reset the counter if not triggered for 0.5s

This causes those effects to apply on the first two shots that hit, but not the third, meaning that missing or firing a third shot essentially have the same properties. The "once per shot fired" prevents a single shot from counting twice towards the cooldown, since the weapon has pierce. It is absolutely crucial that the 0.5s does NOT bleed into the next burst. That is, it must be longer than the shot delay from when the cooldown is incurred + the shot delay on the following shot. In this case, the weapon has 0.45 shot delay, so 0.45/7 + 0.45 = 0.51 is the maximum these timers can have.

The last property handles the "miss during this burst consumes no ammo." Since the Prefire trigger happens before Hit but the Fire trigger happens afterwards, this effectively does:
1. After landing 1 hit,
2. Queue 1 ammo to be given upon firing
3. If the shot hit, cancel this
4. Otherwise, grant the ammo

The 0.2s duration is somewhat arbitrary. It can at most be 0.45s since it cannot apply to the next burst and can be triggered on the last shot of a previous one. In this case, I chose a shorter value since it is only supposed to compensate for misses that may happen when trying to simply hold the burst down (e.g. from stagger animations).

### Multiple Data Swaps

Pulled from FE3's Crescendo Shotgun. This weapon fires 3 weak shots, 2 medium strength shots, and finally 1 powerful shot, decreasing fire rate and costing more ammo with each swap.

```json
"Properties": [
  {
    "Name": "TempProperties",
    "Duration": 1.0,
    "Properties": [
      {
        "Name": "DataSwap",
        "ArchetypeID": 1324,
        "AudioID": 1324,
        "Duration": 999
      },
      {
        "Name": "AmmoMod",
        "ClipChange": -1,
        "Trigger": "PreFire"
      },
      {
        "Name": "TempProperties",
        "Override": true,
        "Duration": 0.6,
        "Properties": [
          {
            "Name": "FireRateMod",
            "Mod": 1.25,
            "Duration": 0.01
          },
          {
            "Name": "DataSwap",
            "ArchetypeID": 2324,
            "AudioID": 2324,
            "Duration": 999
          },
          {
            "Name": "AmmoMod",
            "ClipChange": -3,
            "Trigger": "PreFire"
          }
        ],
        "Trigger": {
          "Activate": "PreFire",
          "ActivateResetDelay": 0.5,
          "Threshold": 2,
          "Apply": "Fire"
        }
      }
    ],
    "Trigger": {
      "Activate": "PreFire",
      "ActivateResetDelay": 0.4,
      "Threshold": 3,
      "Apply": "Fire"
    }
  }
]
```

There is some relation between the Temp Properties' duration, the Trigger reset delays, and the weapon fire rates.
* Temp Properties duration determines how long the user has to "progress" to the next stage. It must be long enough to fire the shots needed. This is set to 1s to fire 2 shots at medium strength and 0.6s to fire the final shot at full strength.
* Trigger reset delay determines how long the user can have between shots to count as progress to the next stage. It must be longer than the shot delay by some amount to account for frame rate inconsistencies. 
* The shot delays for this weapon are 0.14s (weak shots), 0.28s (medium shots), and *0.45s (powerful shot, actual shot delay is 0.56s). Because fire rate modifications happen AFTER the Fire trigger, the shot delay from the next stage applies to the last shot of the previous stage. Hence, the Fire Rate Mod is there to lower the delay between the last medium shot and the powerful shot.

The triggers themselves use PreFire as Activate with Fire as Apply to avoid the same trigger activating one Temp Properties and immediately applying to the next one. The Ammo Mods are there to adjust shot cost: 2 on medium shots and 4 on powerful shots. I use this style instead of adjusting CostOfBullet on the archetypes to both allow firing stronger shots with the last of the ammo and to avoid the reserve number fluctuating a lot.

### Multiple Activate Triggers & Stack Types

Properties don't support multiple trigger objects, but they DO support multiple trigger types on the same coordinator. Once more pulling from FE3, this is the Beam Rifle:

```json
"Properties": [
  {
    "Name": "EnforceFireRate"
  },
  {
    "Name": "ShotModPerTarget",
    "Mod": 1.0075,
    "Cap": 2.5,
    "Duration": 2,
    "CombineModifiers": true,
    "DecayTime": 0.01,
    "StackType": "Add",
    "StackLayer": "Max",
    "Trigger": {
      "Activate": ["Hit", "HitWeakspot"]
    }
  },
  {
    "Name": "ShotMod",
    "Mod": 2.5,
    "Duration": 2,
    "StackType": "Override",
    "StackLayer": "Max",
    "Trigger": "Kill"
  }
]
```

This weapon fires 100 times per second and needs EnforceFireRate to maintain that regardless of FPS. More importantly, there are 2 key effects. The first increases the damage on targets hit by a small amount. The math here is `1.5/0.0075 = 200` since it is using Add StackType, giving 200 hits to reach the cap (2s of firing). By using CombineModifiers, each hit refreshes the duration and keeps the bonus increasing. After 2s of not hitting the target, each individual stack decays in 0.01s, removing 100 stacks per second - the same rate they are applied. This effect also uses 2 triggers: once on hit and once on hitting weakspots. These occur separately, but since Hit is a more generic version of HitWeakspot, hitting weakspots activates both and applies 2 triggers. This causes the damage to ramp twice as fast when hitting weakspots.

The second effect is much simpler, providing a global 2.5x multiplier (matching Cap on the previous effect) after a kill. It cannot stack thanks to the Override StackType and merely refreshes duration on kill.

Both effects use the Max StackLayer, which means that whichever is greater gets used instead. Since the second effect's mod is the same as the first effect's cap, this means that the second effect is essentially always preferred over the former when active. Hence, the second effect could be set to Override StackLayer instead and still achieve the same behavior (Max layer is partially a remnant from an older design where the second effect's mod was less than the first effect's cap).

### Preserve Properties in Override Temp Properties

In some cases, you may want to use TempProperties to "swap" the properties of a weapon for another set without removing all of them. This weapon is fully automatic and fires projectiles, gaining double damage temporarily on crit. When aiming down sights, its projectiles move faster:

```json
"Properties": [
  {
    "ID": 1,
    "Name": "AutoTrigger"
  },
  {
    "ID": "CritBuff",
    "Name": "ShotMod"
    "Mod": 2,
    "Duration": 2,
    "StackType": "Override",
    "Trigger": "PrecHit"
  }
  {
    "Name": "Projectile",
    "Type": "TargetingSmallFast",
    "Speed": 20,
    "Gravity": 0,
    "HitSize": 0.05
  },
  {
    "Name": "TempProperties",
    "Duration": 9999,
    "Override": true,
    "Properties": [
      1,
      "ArmorDamageBuff",
      {
        "Name": "DataSwap",
        "ArchetypeID": 1631,
        "Duration": 9999
      },
      {
        "Name": "Projectile",
        "Type": "TargetingSmallFast",
        "Speed": 60,
        "Gravity": 0,
        "Hitsize": 0.05,
      }
    ],
    "Trigger": {
      "Activate": "Aim",
      "Reset": "AimEnd"
    }
  }
]
```

Since Projectile is a Trait, there cannot be more than one, so the "Override" field on TempProperties is used. The AutoTrigger and ShotMod should still be preserved, however, so ReferenceProperties are used to do so. Properties can only be referenced if they have an ID defined as either an integer or a string. Here, the AutoTrigger is given ID 1 and the ShotMod is given ID "CritBuff". Their references are then added to the TempProperties by placing their ID as a property. Now, they will no longer be disabled when the TempProperties activates.

_A Reference Property can be declared as an object like other properties if desired. To do so, use "ReferenceProperty" as the name and specify the ID with the "ID" field._

### Trigger Inactive Properties

In some cases, you may want a property to be inactive but still receive triggers. This weapon buffs aimed shot damage from hipfire shot hits and buffs hipfire shot damage from aimed shot hits:

```json
"Properties": [
  {
    "ID": "HipBuff",
    "Name": "ShotMod"
    "Mod": 1.1,
    "Cap": 2,
    "Duration": 5,
    "StackType": "Add"
  },
  {
    "Name": "ReferenceTrigger",
    "Properties": ["AimBuff"],
    "Trigger": "Hit"
  },
  {
    "Name": "TempProperties",
    "Duration": 9999,
    "Override": true,
    "Properties": [
      {
        "ID": "AimBuff",
        "Name": "ShotMod"
        "Mod": 1.1,
        "Cap": 2,
        "Duration": 5,
        "StackType": "Add",
        "Trigger": "Empty"
      },
      {
        "Name": "ReferenceTrigger",
        "Properties": ["HipBuff"],
        "Trigger": "Hit"
      },
    ],
    "Trigger": {
      "Activate": "Aim",
      "Reset": "AimEnd"
    }
  }
]
```

This example uses Reference Triggers to apply triggers to the inactive properties. While hipfiring, the HipBuff damage buff is active but it cannot trigger itself since it has no trigger. However, the reference trigger causes hits to add stacks to the AimBuff. When the player aims, it flips: AimBuff becomes active, but now the other reference trigger causes hits to add stacks to the HipBuff. When the player returns to hipfire, the behavior flips again. Note that TempProperties will attempt to trigger any property without a trigger, so AimBuff is given an explicit Empty trigger to prevent it from doing so.
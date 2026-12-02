Causes the weapon to fire projectiles instead of hitscan bullets. Damage modifiers are applied when the projectile lands rather than when the projectile is fired. Backstab damage is calculated using the projectile's movement direction. If TempProperties exist on the weapon, the active properties are saved to the projectile upon firing.

# Fields

### ProjectileType

The base projectile type to use.

- Alt. Names: Type
- Type: ProjectileType
  - Values: TargetingTiny, TargetingSmall, TargetingMedium, TargetingLarge, SemiTargetingQuick, InfectionBomb, TargetingSmallFast, NotTargetingSmallFast, SemiTargetingBoss, SemiTargetingBossArtillery, RagingBoss, NotTargetingBigFast, NotTargetingSmallPellet, TargetSpread
- Default: NotTargetingSmallFast

### ItemID

Specifies an item to fire, rather than a projectile. Affected by MinSpeed and MaxSpeed, but otherwise uses the item's behavior. Ignored if 0.

- Alt. Names: Item
- Default: 0

### MinSpeed

The minimum speed of the projectile (in meters/s).
- Alt. Names: Speed
- Type: float
- Default: 0

### MaxSpeed

The maximum speed of the projectile (in meters/s). If less than MinSpeed, only MinSpeed is used.
- Type: float
- Default: 0

### AccelScale

The scalar multiplied with speed that the projectile accelerates to. Does not apply to gravity.
- Alt. Names: Accel
- Type: float
- Default: 1

### AccelExponent

The exponent used on acceleration progress.
- Alt. Names: AccelExpo
- Type: float
- Default: 1

### AccelTime

The time for the projectile to fully accelerate.
- Type: float
- Default: 0

### Gravity

The gravity scale applied to the projectile.
- Type: float
- Default: 0

### HitSize

The hit detection radius in meters for enemies and padlocks. 0 radius uses line hit detection.
- Alt. Names: Size
- Type: float
- Default: 0

### HitSizeFriendly

The hit detection radius in meters for players.
- Alt. Names: SizeFriendly
- Type: float
- Default: 0

### HitSizeWorld

The hit detection radius in meters for the environment.
- Alt. Names: SizeWorld
- Type: float
- Default: 0

### ModelScale

Scalar applied to the projectile model size.
- Alt. Names: Scale
- Type: float
- Default: 1

### EnableTrail

Enables the projectile's trail FX.

- Alt. Names: Trail
- Type: bool
- Default: true

### TrailColor

The color used for the projectile's trail (if applicable). If black (#000000XX), uses the projectile's original trail color.
- Type: Color
- Default: #000000FF

### TrailWidth

The width of the projectile's trail. If less than 0, uses the projectile's original trail width.
- Type: float
- Default: -1

### TrailTime

The time in seconds that the projectile's trail lasts. If less than 0, uses the projectile's original trail time.
- Type: float
- Default: -1

### TrailCullOnDie

Culls the trail immediately when the projectile ends.
- Type: bool
- Default: true

### GlowColor

The color used for the projectile's glow. If black (#000000XX), uses the projectile's original glow color.
- Type: Color
- Default: #000000FF

### GlowIntensity

The intensity of the projectile's glow.
- Type: float
- Default: 1

### GlowRange

The radius of the projectile's glow. If less than 0, uses the projectile's original glow range.
- Type: float
- Default: -1

### DamageFriendly

Enables direct hit damage to teammates.
- Alt. Names: FriendlyFire
- Type: bool
- Default: true

### DamageOwner

Enables direct hit damage to the user.
- Alt. Names: DamageUser
- Type: bool
- Default: false

### HitFromOwnerPos

Changes hit direction to use the owner's position relative to the target rather than projectile's movement direction. Useful to prevent homing projectiles from dealing back damage when curving behind enemies.
- Alt. Names: HitFromOwnerPosition
- Type: bool
- Default: false

### HitCooldown

Time in seconds before the projectile can hit the same enemy again. If less than 0, can never hit the same enemy twice.
- Type: float
- Default: -1

### HitIgnoreWallsDuration

Time in seconds after a hit during which the projectile ignores walls. Useful when used in tandem with Homing.
- Type: float
- Default: -1

### HitDestroyDamageType

Destroys the projectile when it does a hit with the specified damage type.
- Alt. Names: DestroyDamageType
- Default: Invalid
- Accepted Values: [Damage Types](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger#damage-type-triggers)

### HitDestroyDelay

Delay in seconds before the projectile is destroyed by HitDestroyDamageType.
- Alt. Names: DestroyDelay
- Default: 0

### RicochetCount

Number of times bullets can ricochet off walls before dying.
- Alt. Names: Ricochet
- Type: int
- Default: 0

### RicochetSpeedMod

Modifier on projectile speed upon ricocheting.
- Type: float
- Default: 1

### RicochetSpeedAngleFactor

Fraction of RicochetSpeedMod that is affected by the bounce angle. If perpendicular to the surface, this portion of RicochetSpeedMod fully applies. If parallel, it doesn't apply at all.
- Type: float
- Default: 0

### RicochetIgnorePlayers

Disables owner and friendly player collisions after ricocheting.
- Type: bool
- Default: false

### RicochetResetHits

Resets tracked hits after each ricochet, allowing the projectile to damage previously hit enemies again.
- Type: bool
- Default: false

### RicochetOnHit

Allows ricocheting off targets hit. The projectile must have enough pierce and ricochet remaining to do so.
- Type: bool
- Default: false

### EnableTerrainHitFX

Shows graphics when hitting terrain (bullet holes, dust, and sound).
- Alt. Names: EnableTerrainFX
- Type: bool
- Default: true

### HitCheckCooldown

Interval in seconds between hit detection checks. Consider raising for performance-intensive projectile weapons.
- Type: float
- Default: 0.05

### VisualLerpDist

Distance in meters at which the projectile aligns with its true position. Projectiles fire from the player's viewpoint but visually fire from the weapon, moving toward their true position as they travel. Consider adjusting for fast/slow projectiles or large projectile models that may blind the user.
- Alt. Names: LerpDist
- Type: float
- Default: 5

### MaxRange

Distance in meters that the projectile can fly before disappearing. Ignored if 0 or less.
- Alt. Names: Range
- Type: float
- Default: 0

### Lifetime

The lifetime of the projectile in seconds.
- Alt. Names: MaxLifetime
- Type: float
- Default: 20

### FlyingSoundID

The ID or name of the sound to play when the projectile is spawned. Follows the projectile in flight.

- Alt. Names: FlyingSound
- Type: uint | string
- Default: 0

### DestroyedSoundID

The ID or name of the sound to play when the projectile is destroyed.

- Alt. Names: DestroyedSound
- Type: uint | string
- Default: 0

### StopFlyingSoundOnDestroy

Stops the FlyingSound when the projectile is destroyed.

- Type: bool
- Default: false

### AliveTriggerDelay

Delay in seconds before the Alive trigger begins occurring.
- Type: float
- Default: 0

### AliveTriggerInterval

Time in seconds between Alive triggers.
- Type: float
- Default: 1

### DirChanges

List of DirChange objects that change the direction of the projectile over time.
- Type: List[DirChange]
- Default: []

### StatChanges

List of StatChange objects that change the stats of the projectile over time.
- Type: List[StatChange]
- Default: []

### HomingSettings

Object that defines homing properties for the projectile. Homing projectiles search for targets continuously until one is found, after which they home towards the target until it is no longer valid (hit/died).
- Alt. Names: Homing

# DirChange Fields

### Offsets

(x, y) offsets in degrees to change the direction by. Shots use the offsets in sequence. Generally, multiple offsets should only be used with Multi Shot.
- Type: List[float] | List[List[float]]
  - Accepts [x1, y1, x2, y2, ...] | [[x1, y1], [x2, y2], ...]
- Default: []

### Exponent

The exponent used when interpolating the direction change.
- Type: float
- Default: 1

### Delay

The delay before the change starts.
- Type: float
- Default: 0

### ChangeTime

The time in seconds that the direction change interpolates over.
- Alt. Names: Time, Duration
- Type: float
- Default: 0


# StatChange Fields

### EndFrac

The ending modifier to apply to the stat. Multiplies with other stat modifications.
- Alt. Names: Frac, Mod
- Type: float
- Default: 1

### Exponent

The exponent used when interpolating the modifier.
- Type: float
- Default: 1

### StatType

Specifies the stat to modify.
- Alt. Names: Stat
- Default: Damage
- Accepted Values: Damage, Precision | Prec, Stagger, Backstab

### Delay

The delay before the modification occurs.
- Type: float
- Default: 0

### ChangeTime

The time in seconds that the modifier interpolates over (starting at 1).
- Alt. Names: Time, Duration
- Type: float
- Default: 0

# HomingSettings Fields

### UseSteadyStrength
Changes homing strength logic to maintain constant turn rate. If disabled, homing strength grows weaker the less it needs to turn (vanilla shooter logic).
- Alt. Names: SteadyStrength
- Type: bool
- Default: false

### InitialHomingStrength

Homing strength applied for the first InitialHomingDuration seconds after HomingDelay passes. Ignores distance modifiers.
- Alt. Names: InitialStrength
- Type: float
- Default: 0

### InitialHomingDuration

Duration in seconds after HomingDelay passes during which InitialHomingStrength applies.
- Alt. Names: InitialDuration
- Type: float
- Default: 0

### HomingStrength

Base homing strength applied to projectiles.
- Alt. Names: Strength
- Type: float
- Default: 0

### HomingDelay

Delay in seconds after the shot is fired before homing activates.
- Alt. Names: delay
- Type: float
- Default: 0

### HomingMaxDist

Distance between the projectile and the target at or beyond which homing no longer applies.
- Alt. Names: MaxDist
- Type: float
- Default: 50

### HomingMinDist

Distance between the projectile and the target at or below which homing applies at full strength.
- Alt. Names: MinDist
- Type: float
- Default: 15

### HomingDistExponent

Exponent applied to homing distance scalars when between min and max distances.
- Alt. Names: DistExponent
- Type: float
- Default: 2

### TargetMode

Adjusts the body part targeting behavior.
- Alt. Names: TargetingMode
- Default: Normal
- Accepted values:
  - Normal: Sentry targeting. Aim for the head if it exists, then the body.
  - Body: Aim for the body.
  - Weakspot: Aim for weakspots. Similar to Normal, but can aim for tumors.

### TargetPriority

Adjusts the enemy prioritization behavior.
- Alt. Names: TargetingPriority
- Default: Angle
- Accepted values:
  - Angle: Choose the enemy closest to the projectile's flight direction.
  - Distance: Choose the closest enemy to the projectile.
  - Health: Choose the enemy with the highest maximum health. Ties are resolved by angle.

### SearchAngle

The angle within which targets are detected. If 0, targets are acquired when directly in the search path.
- Alt. Names: Angle
- Type: float
- Default: 0

### SearchRange

The range in meters within which targets are detected.
- Alt. Names: Range
- Type: float
- Default: 0

### SearchCooldown

Cooldown on searches for a valid target, one frame at minimum. Ignored when the current target dies or is hit. Can increase to improve performance when spawning many homing projectiles.
- Alt. Names: Cooldown
- Type: float
- Default: 0.1

### SearchInitialMode

Determines how the first target is chosen.
- Alt. Names: InitialMode
- Default: Normal
- Accepted Values:
  - None: Does not perform any initial search when the projectile spawns.
  - Normal: Follows TargetPriority rules.
  - AimDir | AimDirection: Follows TargetPriority rules, but angle is determined by the user's aim.
  - AutoAim: Chooses the target locked by auto aim. If no lock exists, homing is disabled.

### SearchStopMode

Determines when the projectile stops homing. Multiple values can be combined in any order, e.g. DeadPierce.
- Alt. Names: StopMode
- Default: None
- Accepted Values:
  - None: Homing never stops.
  - Pierce: Stops homing upon hitting an enemy.
  - Dead: Stops homing when the initial target dies.
  - Invalid: Stops homing when if a target is not able to be acquired (either initially or after the current target is hit/dead).

### SearchStayOnTarget

Forces the projectile to remain locked onto its current target until it dies. Overrides Pierce SearchStopMode.
- Alt. Names: StayOnTarget
- Type: bool
- Default: false

### SearchIgnoreWalls

Ignore walls when choosing a target, otherwise selects visible targets. Only picks targets that have an open path to the user. With WallPierce, picks targets that are within open zones.
- Alt. Names: IgnoreWalls
- Type: bool
- Default: false

### SearchIgnoreInvisibility

Allows homing onto untagged shadows (or invisible enemies with EEC). Incompatible with TagOnly.
- Alt. Names: SearchIgnoreInvis, IgnoreInvisibility, IgnoreInvis
- Type: bool
- Default: false

### SearchTagOnly

Restricts homing to tagged enemies.
- Alt. Names: TagOnly
- Type: bool
- Default: false

# Callback Events

Callback events used by [reference-type](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger#reference-triggers) triggers.
- Alive (Default): Invoked while the projectile is alive (flying).
- Destroyed: Invoked whenever the projectile dies (despawns).
- TimeOut: Invoked whenever the projectile dies (despawns) due to Lifetime or MaxRange.
  - These are positional triggers.
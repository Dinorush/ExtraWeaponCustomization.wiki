Highly configurable lock-on system. Locks are acquired automatically when aiming near enemies. While a lock is acquired, bullets are automatically aimed towards the target.

# Fields

### HipActive

Allows utilizing Auto Aim locks from the hip. If disabled, can still acquire locks.
- Alt. Names: Hip
- Type: bool
- Default: false

### AimActive

Allows utilizing Auto Aim locks while aiming. If disabled, can still acquire locks.
- Alt. Names: Aim
- Type: bool
- Default: true

### RequireLOS

Requires line of sight to obtain a lock.
- Type: bool
- Default: true

### Angle

The angle within which targets are detected. This represents the angle from the reticle, not the entire angle (e.g. a value of 90 covers 180 degrees). If 0, targets are acquired by directly looking at them.
- Type: float
- Default: 0

### Range

The range in meters within which targets are detected.
- Type: float
- Default: 0

### LockTime

The time in seconds it takes to acquire a lock.
- Type: float
- Default: 0

### LockDecayTime

The time in seconds it takes to lose all lock progress when no target exists.
- Type: float
- Default: 0

### StayOnTarget

Forces the lock to stay on its current target until they are no longer valid.
- Type: bool
- Default: false

### StayRequireLOS

Requires line of sight to maintain a lock when StayOnTarget is enabled.
- Type: bool
- Default: true

### StayAngle

The angle within which a lock is maintained when StayOnTarget is enabled. If < 0, Angle is used instead.
- Type: float
- Default: -1

### StayRange

The range in meters within which a lock is maintained when StayOnTarget is enabled. If < 0, Range is used instead.
- Type: float
- Default: -1

### ResetOnNewTarget

Resets the lock progress when acquiring a new target.
- Type: bool
- Default: false

### RequireLock

Requires the weapon to have a lock before it can shoot. Burst weapons still fire their full burst even if the lock is lost partway.
- Type: bool
- Default: false

### LockWhileEmpty

Allows locking while the magazine is empty.
- Type: bool
- Default: true

### TagOnly

Requires targets to be tagged before they can be locked.
- Type: bool
- Default: false

### IgnoreInvisibility

Allows locking onto untagged shadows (or invisible enemies with EEC). Incompatible with TagOnly.
- Alt. Names: IgnoreInvis
- Type: bool
- Default: false

### TargetMode

Adjusts the body part targeting behavior.
- Alt. Names: TargetingMode
- Default: Normal
- Accepted values:
  - Normal: Sentry targeting. Aim for the head if it exists, then the body.
  - Body: Aim for the body.
  - Weakspot: Aim for weakspots not blocked by other body parts. Similar to Normal, but can aim for tumors.

### TargetPriority

Adjusts the enemy prioritization behavior.
- Alt. Names: TargetingPriority
- Default: Angle
- Accepted values:
  - Angle: Choose the enemy closest to the user's aim.
  - Distance: Choose the closest enemy.
  - Health: Choose the enemy with the highest maximum health. Ties are resolved by angle.

### FavorLookPoint

Prioritizes the user's aim if they are looking directly at the locked enemy.
- Alt. Names: FavourLookPoint
- Type: bool
- Default: false

### HomingOnly

Disables automatic aim. Should be used in tandem with the ["AutoAim" SearchInitialMode](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Projectile-%5BGun%5D#searchinitialmode) property on Projectile's homing settings.
- Type: bool
- Default: false

### LockedColor

Color of the reticle when a target is fully locked and automatic aim should be used.
- Type: Color
- Default: #FF4C1AFF

### LockingColor

Color that the reticle fades into when locking and remains at for locked targets when automatic aim should not be used.
- Type: Color
- Default: #CC4C33FF

### LockScale

Scalar applied to the reticle graphic size.
- Type: float
- Default: 1

### UseTrigger

Changes the locking to only search enemies that have been triggered upon.
- Alt. Names: TriggerType
- Type: bool
- Default: false

### Trigger

Inactive unless UseTrigger is enabled. Adds enemies triggered upon to the possible lock targets.
- Alt. Names: TriggerType
- Type: Trigger
  - Valid Activate Triggers: Empty, Prehit, Hit, Damage, Charge, Stagger
- Default: Invalid

# Callback Events

Callback events used by [reference-type](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger#reference-triggers) triggers.
- Locked (Default): Invoked whenever auto aim is fully locked.
- Unlocked: Invoked whenever auto aim is no longer fully locked.
- New Lock: Invoked whenever auto aim fully locks onto a new target.
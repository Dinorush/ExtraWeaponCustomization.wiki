Pushes the user in a direction.

# Fields

### Force

Speed of the push, in meters per second.

- Type: float
- Default: 0

### Offset

(x, y) offset in degrees to push the player towards. x specifies the yaw (positive = right), y specifies the pitch (positive = up).

- Type: List[float]
  - Accepts [x, y]
- Default: [0, 0]

### FrictionDelay

Delay in seconds after the first time a push is applied to a player before friction begins acting.

- Type: float
- Default: 0.1

### RepeatFrictionDelay

Delay in seconds after a push is applied to a player with an ongoing push before friction begins acting.

- Type: float
- Default: 0.1

### FrictionStrength

Friction strength applied on the ground relative to the current push force.

- Type: float
- Default: 8

### ConstantFriction

Friction strength applied on the ground regardless of the current push force.

- Type: float
- Default: 1


### AirFrictionStrength

Friction strength applied in the air relative to the current push force.

- Type: float
- Default: 1

### AirConstantFriction

Friction strength applied in the air regardless of the current push force.

- Type: float
- Default: 1

### HorizontalCap

Object that defines how horizontal force is capped. Can accept a single value as a shortcut to specify Cap only.

- Type: float | Cap Object

### VerticalCap

Object that defines how vertical force is capped. Can accept a single value as a shortcut to specify Cap only.

- Type: float | Cap Object

### VerticalScale

Modifier on the vertical component of applied pushes.

- Type: float
- Default: 1

### NormalizeForce

Normalizes push force to always use Force amount, regardless of VerticalScale's effect.

- Type: float
- Default: false

### ApplyToTarget

If triggered by hitting another player, applies the push to the player hit rather than the user.

- Type: bool
- Default: false 

### Trigger

The trigger for this effect. Only applies to enemies. Resets will not clear pings, only cooldowns and accumulated triggers.

- Alt. Names: TriggerType
- Type: Trigger
  - Requires [Hit Triggers](https://github.com/Dinorush/ExtraWeaponCustomization/wiki/Trigger#hit-triggers)
- Default: Hit

# Push Object Fields

### Cap

Maximum allowed speed for this effect. Ignored if 0.

- Type: float
- Default: 0

### SoftCap

Speed threshold after which force is scaled by SoftCapMod. Ignored if 0.

- Type: float
- Default: 0

### SoftCapMod

Modifier applied to force above the SoftCap threshold.

- Type: float
- Default: 0.5

### IncludeVelocity

Includes the user's velocity when capping applied force, rather than only using this effect's current force. Always applied for vertical velocity.

- Type: bool
- Default: true
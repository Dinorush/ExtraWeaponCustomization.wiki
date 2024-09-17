Causes the weapon to fire projectiles instead of hitscan bullets. Damage modifiers are applied when the projectile lands rather than when the projectile is fired. Backstab damage is calculated using the projectile's movement direction.

# Fields

### ProjectileType

The base projectile type to use.

- Alt. Names: Type
- Type: ProjectileType
  - Values: TargetingTiny, TargetingSmall, TargetingMedium, TargetingLarge, SemiTargetingQuick, InfectionBomb, TargetingSmallFast, NotTargetingSmallFast, SemiTargetingBoss, SemiTargetingBossArtillery, RagingBoss, NotTargetingBigFast, NotTargetingSmallPellet, TargetSpread
- Default: NotTargetingSmallFast

### Speed

The speed of the projectile (in meters/s).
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

The hit detection radius in meters for entities (enemies/players/padlocks). 0 radius uses line hit detection.
- Alt. Names: Size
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

### GlowColor

The color used for the projectile's glow (if applicable). If black (#000000XX), uses the projectile's original glow color.
- Alt. Names: Color
- Type: Color
- Default: #000000FF

### GlowRange

The radius of the projectile's glow. If less than 0, uses the projectile's original glow range.
- Alt. Names: Range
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

### VisualLerpDist

Distance in meters at which the projectile aligns with its true position. Projectiles fire from the player's viewpoint but visually fire from the weapon, moving toward their true position as they travel. Consider adjusting for fast/slow projectiles or large projectile models that may blind the user.
- Alt. Names: LerpDist
- Type: float
- Default: 5

### Lifetime

The lifetime of the projectile in seconds.
- Alt. Names: MaxLifetime
- Type: float
- Default: 20
Checks for enemy hits in a larger radius around the bullet. Does not check for environment or friendly hits. If a hit enemy was already directly hit, the direct hit position is used instead. **Highly recommended** to use with PierceBugFix, as the larger bullet radius can easily consume more pierce checks. Incompatible with Projectile; use its HitSize field instead.

# Fields

### HitSize

Additional radius in meters to check for hits.

- Alt. Names: Size
- Type: float
- Default: 0
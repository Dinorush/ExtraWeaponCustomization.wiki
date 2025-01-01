Modifies the starting amount of ammunition and amount of ammunition received when using an ammo pack. Effectively, adjusts what the game thinks the reserve capacity is for ammo calculations without modifying the true reserve capacity.

Only 1 of the "AmmoCapRel", "AmmopackRefillRel", and "CostOfBullet" fields should be used. They are all equivalent in effect.

# Fields

### AmmoCapRel

The modifier on reserve capacity for ammunition changes. Conflicts with AmmopackRefillRel and CostOfBullet.
- Alt. Names: AmmoCap, CapRel, Cap
- Type: float
- Default: 1

### AmmopackRefillRel

Specifies the fraction of reserves an ammopack should refill (e.g. 0.2 = 20%), modifying the reserve capacity for ammunition changes to match this behavior. Ignored if 0 or less. Conflicts with AmmoCapRel and CostOfBullet otherwise.
- Alt. Names: AmmopackRefill, AmmoRefillRel, AmmoRefill, RefillRel, Refill
- Type: float
- Default: 0

### CostOfBullet

Specifies the CostOfBullet to use, modifying the reserve capacity for ammunition changes to match this behavior. Ignored if 0 or less. Conflicts with AmmoCapRel and AmmopackRefillRel otherwise.
- Type: float
- Default: 0

### ApplyOnDrop

Applies the modifier to the starting ammo given to the weapon.
- Type: bool
- Default: true
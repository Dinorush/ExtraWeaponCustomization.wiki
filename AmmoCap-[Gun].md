Modifies the starting amount of ammunition and amount of ammunition received when using an ammo pack. Effectively, adjusts what the game thinks the reserve capacity is for ammo calculations without modifying the true reserve capacity.

Only 1 of the fields should be used. They are all equivalent in effect.

# Fields

### AmmoCapRel

The modifier on reserve capacity for ammunition changes.
- Alt. Names: AmmoCap, CapRel, Cap
- Type: float
- Default: 1

### AmmopackRefillRel

Specifies the fraction of reserves an ammopack should refill (e.g. 0.2 = 20%), modifying the reserve capacity for ammunition changes to match this behavior. Ignored if 0 or less.
- Alt. Names: AmmopackRefill, AmmoRefillRel, AmmoRefill, RefillRel, Refill
- Type: float
- Default: 0

### CostOfBullet

Specifies the CostOfBullet to use, modifying the reserve capacity for ammunition changes to match this behavior. Ignored if 0 or less.
- Type: float
- Default: 0
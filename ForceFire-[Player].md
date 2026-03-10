Forces the gun to fire when triggered. Incurs recoil/shot cooldown, even if not held. Burst weapons will trigger a full burst if not already firing, otherwise, they will fire a single bullet.

# Fields

### RequiredState

Restricts the effect to only fire if the required conditions are met. Multiple values can be combined in any order, e.g. ReadyHeld.
- Alt. Names: Required
- Values:
  - None (Default): No restrictions.
  - Ready: The weapon must be off shot cooldown to fire.
  - Held: The weapon must be equipped to fire.
  - All: Require all restrictions.
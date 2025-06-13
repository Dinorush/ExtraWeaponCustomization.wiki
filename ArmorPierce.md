Causes bullets to bypass a portion of armor or deal bonus damage to armor, depending on specified behavior. Does not apply to Explosive, DamageOverTime, or Shrapnel.

# Fields

### Pierce

The pierce value to use.

- Type: float
- Default: 1

### Type

The type of pierce to use. Accepts the following values:
- Pierce (Default): Reduces the effect of armor by the `Pierce` fraction. If greater than 1, damage is increased above normal.
  - E.g. 0.5 `Pierce` on an armor multiplier of 0.1 gives an effective armor multiplier of 0.55.
- Multi | Multiply: Multiplies damage dealt to armor by the `Pierce` amount.
- Override: Ignores existing armor, multiplying damage dealt by the `Pierce` amount instead.
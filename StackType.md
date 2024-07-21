Enum used to determine how modifiers stack.

# Values

### Override

Modifiers do not stack. Applying a new modifier refreshes the duration. Total modifier is `[Modifier]` when active.

As a layer, overrides the final modifier to be `[Modifier]` when active.
- Alt. Names: None

### Add

Modifiers stack additively. Total modifier is `[1 + (Modifier - 1) * Num of Modifiers]`.

As a layer, sums with other Add layers: `[1 + (ModifierA - 1) + (ModifierB - 1) + ...]`. The final sum is multiplied with Multiply layers.

### Multiply

Modifiers stack multiplicatively. Total modifier is `[Modifier ^ Num of Modifiers]`

As a layer, multiplies with other Multiply layers: `[ModifierA * ModifierB * ...]`. Multiplied with the sum of Add layers.
- Alt. Names: Mult
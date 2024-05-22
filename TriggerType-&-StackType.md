# TriggerType

Enum used to determine what triggers an effect.

## Values

### OnFire

Triggers after a shot is fired. Does not take effect on the shot that triggered it.
- Alt. Names: OnShot

### OnHit

Triggers after a shot or explosion hits an enemy. Does not take effect on the hit that triggered it, but affects consecutive hits on piercing shots.

### OnHitBullet

Triggers after a shot hits an enemy. Does not take effect on the hit that triggered it.

### OnHitExplosive

Triggers after an explosion hits an enemy. Does not take effect on the hit that triggered it.
- Alt. Names: OnHitExplo

### OnPrecisionHit

Triggers after hitting an enemy weakpoint. Does not take effect on the hit that triggered it.
- Alt. Names: OnPrecHit
- Has same variations as OnHit, e.g. OnPrecisionHitBullet

### OnKill

Triggers after killing an enemy.

### OnPrecisionKill

Triggers after killing an enemy with a weakspot hit.
- Alt. Names: OnPrecKill

### OnReload

Triggers when a reload updates the number of bullets in the clip.

# StackType

Enum used to determine how modifier instances can stack.

## Values

### None

Modifiers do not stack. Applying a new modifier refreshes the duration. Total modifier is `[Modifier]` when active.

### Add

Modifiers stack additively. Total modifier is `[1 + (Modifier - 1) * Num of Modifiers]`.

### Multiply

Modifiers stack multiplicatively. Total modifier is `[Modifier ^ Num of Modifiers]`
- Alt. Names: Mult
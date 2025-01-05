Applies a damage multiplier to tumor damage. Cannot deal less than non-weakspot damage.

# Fields

### TumorDamageMulti

The damage multiplier applied to tumors.

- Alt. Names: TumorMulti, Multi
- Type: float
- Default: 1

### BypassCap

Damage dealt to tumors bypasses their health cap.

- Alt. Names: BypassTumorCap
- Type: bool
- Default: false

### OverrideWeakspotMulti

Overrides the tumor's weakspot multiplier, setting the total multiplier to TumorDamageMulti.
- Alt. Names: OverrideMulti, Override
- Type: bool
- Default: false
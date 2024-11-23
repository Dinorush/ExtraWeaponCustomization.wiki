Refers directly to another property on the same weapon by its unique ID. IDs only need to be unique within the weapon's property list. This can preserve behavior through Temp Properties with override enabled. References cannot add a property more than once but will keep it active.

Reference Properties can be added without a full object block. Placing an ID inside a property list will implicitly create a Reference Property using that ID.

# Fields

### ID

The unique ID to reference. IDs can be specified on any other property with the field "ID". 0 is ignored. Only searches for IDs on the weapon it is held by; cannot pull properties from other weapons.

- Alt. Names: ReferenceID
- Type: int | string
- Default: 0
Generates a noise where the trigger occurs (on the user if not using a hit trigger). Uses the enemies' weapon detection distance as a base for audible range. Due to limitations in the stealth system, enemies cannot wake using the Alert system if they are more than one room away. If long range cases are needed, consider enabling UseNoiseSystem.

# Fields

### FakeAlertRadius

Range in meters within which fake pulses are triggered on enemies (purely visual).

- Alt. Names: FakeAlert
- Type: float
- Default: 0

### AlertRadius

Range in meters within which standard stealth interactions are triggered on enemies. Enemies that are asleep transition to alert and alert enemies will accrue buildup/pulsing based on AlertAmount. Note: this exists separately from other stealth mechanics and will not contribute to movement/flashlight mechanics. Each Noise has its own buildup.

- Alt. Names: Alert
- Type: float
- Default: 0

### AlertAmount

The fraction of buildup to give to enemies in AlertRadius (e.g. 0.2 = 20%). Enemies are woken up when this accumulates to 1 and it resets when they go back to sleeping.

- Type: float
- Default: 0

### WakeupRadius

Range in meters within which enemies are instantly woken up like normal guns.

- Alt. Names: Wakeup
- Type: float
- Default: 0

### SoundID

The ID or name of the sound to play.

- Alt. Names: Sound
- Type: uint | string
- Default: 0

### LocalSoundID

The ID or name of the sound to play only to the user. If nonzero, SoundID will not play to the user.

- Alt. Names: LocalSound
- Type: uint | string
- Default: 0

### FollowUser

Played sound follows the player rather than staying at its creation position. Overrides the position if the effect has a positional trigger.
- Alt. Names: Follow
- Type: bool
- Default: false

### CrossDoorMode

Determines how sound passes through open doors/room dividers. *Normal is not supported, unlike Silence.
- Alt. Names: CrossDoors, CrossDoor
- Default: NoPenalty
- Accepted Values:
  - None: Sound does not pass through doors.
  - NoPenalty: Sound passes through doors with no penalty.

### UseNoiseSystem

Uses the vanilla noise system (e.g. breaking padlocks). Incompatible with Alert fields and ignores enemy weapon detection distance.
- Alt. Names: NoiseSystem
- Type: bool
- Default: false

### Trigger

The trigger condition for this effect. If the trigger does not occur on a specific position/entity, the noise is created on the user.
- Alt. Names: TriggerType
- Type: Trigger
  - Positional Activate Triggers: BulletLanded, ChargeLanded, Prehit, Hit, Damage, Charge, Kill
- Default: Invalid
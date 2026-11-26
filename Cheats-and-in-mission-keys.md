
**Where:** vehicle panel → **Cheats** (step 4, or step 3 without [custom vehicles](Custom-vehicles)). The step's summary
says how many are active (*n active*, or *None*).

![The Cheats step of an F-14B: six cheats on, Ace crew, auto repair off](images/cheats-and-in-mission-keys-step.png)

## The cheats

Each cheat is a switch with what it does under its name. Some only show for some vehicles.

| Cheat | What it does |
|---|---|
| **Invulnerable** | Your vehicle can't be destroyed. With custom vehicles its damage model is made 1000× tougher; ground vehicles and ships are also repaired instantly. AI aircraft still attack you. A crash into the ground still kills you. |
| **Unbreakable airframe** | Aircraft and helicopters only, custom vehicles: no wings torn off by overspeed or G (Mach limit included); gear, flaps and canopy don't break either. |
| **Super mobility** | Ground vehicles and aircraft only, custom vehicles. Ground vehicles: engine power ×4, top speed ×2, brakes ×3. Aircraft: much faster roll and pitch, tighter turns (more lift, bigger and quicker controls, less inertia), half the drag, engine power / thrust ×3, 40 % lighter. Pair it with Unbreakable airframe. A value set under [Modifications](Modifications) wins. |
| **Unlimited ammo** | The game refills your ammo when you run out. |
| **No reload** | Instant rearm, and near-instant reload on every gun. Gun reload needs custom vehicles; without them only the rearm is instant. |
| **Unlimited fuel** | Fuel never runs out (it overrides the Fuel step). |
| **No collisions** | Your vehicle ignores collisions (experimental). |
| **Targets come back** | Destroyed targets of the scenario are repaired and brought back every 20 s, where they are. Enemy tanks added in the map editor come back at their start 20 s after being destroyed (their own **When destroyed** setting wins). Enemy waves aren't: a wave only ends when its units are destroyed. |
| **In-mission keys** | Switch options while you play, see below. |

Without custom vehicles, the cheats that need them say *(Needs custom vehicles.)*, and **No reload** says only the rearm
is instant.

Under the switches:

- **Crew**: **Default**, **Expert** or **Ace**: max crew skills plus the expert / ace qualification, as the game's event
  missions hand them out. Untested in user missions.
- **Auto repair & rearm**: fully repairs and rearms your vehicle every N seconds (5 to 60 s; *Off* at 0). It isn't used
  with **Invulnerable**, which already keeps you alive.

Whether the enemies shoot is a setting of the map, not a cheat: **Enemy units** *As in the scenario*, *Don't shoot
back* or *Shoot* ([Maps](Maps#map-settings)). *Shoot* makes the enemies that hold their fire in the scenario (test-drive
targets) fire at will, to test invulnerability and countermeasures; units set in the map editor keep their setting.

## In-mission keys

Switch options **while you play**, with the game's **Quick radio messages**:

1. In the game's controls, give keys to Quick radio messages #1 to #6 and #9.
2. In the Cheats step, turn on **In-mission keys**, and create the mission.
3. In the mission:

| Quick radio message | Does |
|---|---|
| #1 | Invulnerable on / off (starts as the **Invulnerable** cheat) |
| #2 | No reload on / off (starts as the **No reload** cheat) |
| #3 | Passive targets on / off: the enemies hold their fire (starts on with *Don't shoot back*) |
| #4 | Repair: full repair and rearm |
| #5 | Bring the targets back (as **Targets come back**, at once) |
| #6 | Back to the start (an aircraft keeps its start speed) |
| #9 | Shows the keys |

#3 and #5 only exist when the mission has enemy units. A hint says *WTFTD keys: Quick radio message #9 shows them* at the
start, and each key says what it switched (*Invulnerable: on*…), in the app's language.

There is no picture of the keys at work: they only show in the game.

## How it works underneath

Most cheats are the game's own mission options and triggers written into the mission (repair, refill, fuel, the targets'
fire orders, bringing units back). The ones marked *custom vehicles* change the vehicle's file instead: the damage model's
toughness, the flight model's breaking limits, engine power, mass, drag and controls (see [Custom vehicles](Custom-vehicles)).
The in-mission keys are mission triggers that listen for your quick radio messages. When the mission starts, a hint lists
the cheats in use (*WTFTD cheats: …*), to show the triggers run.

## Limits and what's checked in game

- Checked in game: Invulnerable (AI aircraft still come at you), Unbreakable airframe (past Mach 3, hard pulls), Super
  mobility on a T-72A, a Bf 109 F-4 and an F-14B.
- **Not checked in game yet**: the in-mission keys (whether a key held a little long switches twice, whether the radio
  message also shows in the chat), and **Targets come back** (whether the AI units do come back within 20 s).
- **Crew** levels are untested in user missions; **No collisions** is experimental.
- Unlimited ammo doesn't refill the launchers of a SAM battery: they are units of their own.
- In [Challenges](Challenges), cheats are off.

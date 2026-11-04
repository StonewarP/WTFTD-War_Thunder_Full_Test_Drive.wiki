# Cheats and in-mission keys

**Where:** vehicle panel → **Cheats** (step 4). The step's summary says how many are active.

![Cheats](https://raw.githubusercontent.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/main/docs/screenshots/04-cheats.png)

## The cheats

| Cheat | What it does |
|---|---|
| **Invulnerable** | Your vehicle can't be destroyed. With custom vehicles its damage model is made 1000× tougher; ground vehicles and ships are also repaired instantly. AI aircraft still attack you. A crash into the ground still kills you. |
| **Unbreakable airframe** | Aircraft and helicopters, custom vehicles: no wings torn off by overspeed or G (Mach limit included); gear, flaps and canopy don't break either. |
| **Super mobility** | Custom vehicles. Ground vehicles: engine power ×4, top speed ×2, brakes ×3. Aircraft: much faster roll and pitch, tighter turns (more lift, bigger and quicker controls, less inertia), half the drag, engine power / thrust ×3, 40 % lighter. Pair it with Unbreakable airframe. A value set under [Modifications](Modifications) wins. |
| **Unlimited ammo** | The game refills your ammo when you run out. |
| **No reload** | Instant rearm, and near-instant reload on every gun. Gun reload needs custom vehicles; without them only the rearm is instant. |
| **Unlimited fuel** | Fuel never runs out (it overrides the Fuel step). |
| **Auto repair & rearm** | Fully repairs and rearms your vehicle every N seconds. |
| **Targets don't shoot back** | Enemy units of the scenario can't fire. |
| **Targets shoot** | Enemies that hold their fire in the scenario (test-drive targets) fire at will, to test invulnerability and countermeasures. Units set in the map editor keep their setting. |
| **Targets come back** | Destroyed targets of the scenario and the ones added in the map editor are repaired and brought back every 20 s. |
| **No collisions** | Your vehicle ignores collisions (experimental). |
| **Crew** | Default, Expert or Ace: max crew skills plus the expert / ace qualification. Untested in user missions. |
| **In-mission keys** | See below. |

The map's own settings also set the enemies: **Enemy units** *As in the scenario*, *Don't shoot back* or *Shoot*
([Maps](Maps#map-settings)).

## In-mission keys

Switch options **while you play**, with the game's **Quick radio messages**:

1. In the game's controls, give keys to Quick radio messages #1 to #6 and #9.
2. In the Cheats step, turn on **In-mission keys**, and create the mission.
3. In the mission:

| Quick radio message | Does |
|---|---|
| #1 | Invulnerable on / off |
| #2 | No reload on / off |
| #3 | Passive targets on / off |
| #4 | Repair |
| #5 | Bring the targets back |
| #6 | Back to the start |
| #9 | Shows the keys |

A hint says *WTFTD keys: Quick radio message #9 shows them* at the start, and each key says what it switched (in the app's
language).

## How it works underneath

Most cheats are the game's own mission options and triggers written into the mission (repair, refill, fuel, the targets'
fire orders, bringing units back). The ones marked *custom vehicles* change the vehicle's file instead: the damage model's
toughness, the flight model's breaking limits, engine power, mass, drag and controls (see [Custom vehicles](Custom-vehicles)).
The in-mission keys are mission triggers that listen for your quick radio messages.

## Limits and what's checked in game

- Checked in game: Invulnerable (AI aircraft still come at you), Unbreakable airframe (past Mach 3, hard pulls), Super
  mobility on a T-72A, a Bf 109 F-4 and an F-14B.
- **Not checked in game yet**: the in-mission keys (whether a key held a little long switches twice, whether the radio
  message also shows in the chat), and **Targets come back** (whether the AI units do come back within 20 s).
- **Crew** levels are untested in user missions; **No collisions** is experimental.
- Unlimited ammo doesn't refill the launchers of a SAM battery: they are units of their own.
- In [Challenges](Challenges), cheats are off.

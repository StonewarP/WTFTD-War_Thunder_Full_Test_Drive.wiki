
**Where:** vehicle panel → **Modifications** (step 3). Shown only with [custom vehicles](Custom-vehicles) on (the
default); without them the step is gone and Cheats becomes step 3.

Change a vehicle's numbers, swap its parts, or give it another weapon.

## How the values work

- Each value shows the stock one in grey in its box and under it (*Stock: …*). Type a new value to change it: the box
  turns gold.
- **Back to stock** (the arrow beside a changed value) resets that value. **Reset all modifications**, at the end of the
  step, resets them all.
- The step's summary says *n changed*, or *Stock*.
- A note at the top says how the vehicle is built: for aircraft and helicopters (default method), *Custom aircraft*: a
  new aircraft, copy of this one with your changes, no host needed; for the others, *Custom vehicle*: a copy loaded in
  place of the host vehicle you own (see [Custom vehicles](Custom-vehicles)).

## Aircraft and helicopters

![The Modifications step of an F-14B: flight model, sensors, engine, avionics, voices](images/modifications.png)

**Flight model** (each value only when the aircraft has it):

- **Empty mass** (kg) and **Fuel** (kg, the tanks' capacity).
- **Engine thrust** (×): a multiplier of the jet engines' thrust.
- **Throttle boost** and **WEP / afterburner boost** (×): the game's own boost factors.

**Sensors**: one line per sensor the aircraft has (**Radar**, **Radar warning receiver**, **Missile warning**,
**Laser warning**): keep it (*… · As it is*) or swap it for any other of the game of the same kind. The kinds it lacks get
a line too, on *Nothing*: pick one to add it.

**Engine**: **Engine of** another aircraft of the same type (aircraft or helicopter): jets from jets, propellers from
propellers. *As it is* keeps its own.

**Avionics**: on or off, starting from what the aircraft has: **Laser designator**, **Point of interest**, **Helmet
sight**, **CCIP for guns**, **CCIP for rockets**, **CCIP for bombs**, **CCRP for bombs**, **CCRP for guns**.

Older aircraft whose guns are listed on the aircraft itself also get the gun values below.

## Tanks and other ground vehicles

![The Modifications step of a T-72A: mobility, voices, and the main gun with one of its shells](images/modifications-tank.png)

**Mobility**: **Engine power** (hp), **Max RPM**, **Empty mass** (kg), **Brake force** (N) and **Top speed** (×, a
multiplier).

## Guns (tanks, ships, boats, older aircraft)

One group per gun of the vehicle, named after it (`×5` for five identical guns):

- **Turret traverse** and **Gun elevation speed** (°/s);
- **Ammo capacity** (rounds);
- **Reload** (s) for ground vehicles, **Time between shots** (s) for the others;
- **Replace with** (aircraft: in [Ammunition](Ammunition)): another weapon of a ground vehicle or a ship in place of this gun - any of their
  guns, missile and rocket launchers. The shells picked in [Ammunition](Ammunition) were the old gun's, so the mission
  drops them;
- **Shell to edit** picks one of the gun's shells (`● n` shows how many of its values you changed), then its values:
  **Muzzle velocity** (m/s), **Projectile mass** (kg), **Explosive mass** (kg), **HEAT penetration** (mm), **Rod working
  length (APFSDS pen.)** (mm), each when the shell has it.

![A destroyer: crew language set to Great Britain, the 5-inch guns replaced by Aster-30 launchers](images/modifications-ship.png)

Ships and boats have no mobility or flight model values: only voices and guns.

## Voices (every vehicle)

- **Crew language**: the crew speaks the language of another country (through the mission's country).
- **Cockpit warning voice** (aircraft and helicopters): Betty, Rita or Xiao906.
- **Special crew voice** (the others): Kate, Elsa, Maria, Emily, Usagi or Ling.

The crew speaks the language of its country when the game's Crew language option is on *Auto* (outside arcade) or
*Crew country*. Special voices need the game's *Use special crew voice-over*. WTFTD doesn't touch the game's sound
options.

The **Super mobility** cheat also changes mobility values ([Cheats](Cheats-and-in-mission-keys)); a value you set here wins.

## How it works underneath

WTFTD writes a [custom vehicle](Custom-vehicles) file that `include`s the real vehicle's file and changes your values with
`@override:` lines. For jets, the thrust change scales the flight model's thrust table, which is where the game takes
their maximum thrust from. Weapons and sensors you swap in are referenced from the game's own files. The real vehicle's
file is never changed, so only your offline missions use the modified vehicle.

## Limits and what's checked in game

- Checked in game: jet **Engine thrust** (F-14B), and the mobility changes behind Super mobility on a T-72A, a Bf 109 F-4
  and an F-14B.
- **Not checked in game yet**: the other modifications, including the ground vehicles' own values, another radar or warning
  receiver, another engine, avionics, a gun replaced by another weapon, and voices. Change one thing at a time and see
  what it does (the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md)
  lists them).
- A custom tank may speak its host vehicle's language: not checked.
- One custom vehicle per type at a time: the last mission you create defines it.
- Vehicles from installed vehicle packages ([Mods](Mods)) are used as they are: no custom vehicle is made for them, so
  modifications don't apply to them.

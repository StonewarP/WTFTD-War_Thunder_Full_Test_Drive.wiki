
A mission is **a vehicle + a map**. Pick them in any order: they meet in the **bottom bar**, which creates the mission.

![Vehicle browser](https://raw.githubusercontent.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/main/docs/screenshots/01-browse.png)

## Step by step

1. **Pick a vehicle.** In **Vehicles**, find it in the grid or the research tree (or type its name in the search box,
   Ctrl K) and click it. Its **vehicle panel** opens.
2. **Set it up** in the panel. Its steps start closed; open the ones you need:
   1. **Loadout** - an official preset or your own pylon by pylon ([Loadouts and pylons](Loadouts-and-pylons)).
   2. **Ammunition** - shells, belts, flares / chaff ([Ammunition](Ammunition)).
   3. **Modifications** - engine, mass, reload, shells… (only with [custom vehicles](Custom-vehicles) on)
      ([Modifications](Modifications)).
   4. **Cheats** - invulnerable, unlimited ammo, targets come back… ([Cheats and in-mission keys](Cheats-and-in-mission-keys)).
   5. **Fuel** - aircraft and helicopters only: the share of the tanks filled at spawn.
   6. **Advanced** - *All modifications* unlocked or *Stock*.

   The **full screen** button, next to *Close*, spreads the panel over the window with every step open: the vehicle on
   the left, the loadout in the middle (all the pylons without scrolling sideways), the other steps on the right. Esc,
   the same button or another tab brings back the side panel; the choice is kept for the next vehicle.
3. Click **Select vehicle** at the bottom of the panel: the vehicle goes into the bottom bar.
4. **Pick a map.** In **Maps**, click a map, then **Choose** one of its variants (scenarios). The maps that suit your
   vehicle come first. **Edit on the map** opens the [Scenario editor](Scenario-editor) if you want to move, add or
   remove targets, or change where you start.
5. Click **Create mission** in the bottom bar. A message says *Mission created* with the file name and its title in the game.
6. Click the game's pill at the top (red *Game closed* ▶: a click launches War Thunder; green *Game running* once it is), then in the game open **Single missions → User missions** and pick the
   mission by its title.

## The bottom bar

| Part | What it does |
|---|---|
| **Vehicle** | The selected vehicle. Click it to open its panel, × to remove it. |
| **Map** | The chosen map variant (or your saved one from [My maps](Maps#my-maps)). *Not made for this vehicle* warns about a map that doesn't suit it. |
| Gear (**Mission**) | The mission's own settings: mission type, difficulty, title, file name and description. |
| Save (**Save this mission (vehicle + map)**) | Keeps the pair in [My missions](My-missions), to create it again later. |
| **Create mission** | Writes the mission file into the game's `UserMissions` folder. |

The **Mission** window:

- **Mission type**: *Single mission (recommended)* or *Test flight (original)*.
- **Difficulty**: *Chosen in the game at launch* (the game asks, as before), or Arcade, Realistic or Simulator. Once one
  is picked, the settings of the game's *Custom* difficulty window show, filled with the game's preset for the kind of
  vehicle (aircraft, tank or ship). Change any of them on its own: Realistic with the lead marker, for example. ● marks a
  setting changed from the preset, **Reset** brings the preset back. Each difficulty keeps its own changes, and a mission
  saved in [My missions](My-missions) keeps them too.
- **Mission title (shown in game)** and **File name**: automatic until you change them. A custom title only applies to the
  vehicle and map it was written for.
- **Description**: shown under the mission in the game's list (what to test, what to do…).

## How it works underneath

WTFTD takes the chosen official scenario from the game files (its targets, triggers and respawn logic), puts your vehicle
and its setup in it, applies the map's settings and your editor changes, and writes a `.blk` mission into
`War Thunder/UserMissions/`. With [custom vehicles](Custom-vehicles) on (the default), it also writes the extra files that
let the game load a vehicle you don't own, with your modifications and pylons. **Preview .blk** in the vehicle panel shows
the mission file before you create it.

A difficulty picked in the **Mission** window goes into the mission as the game's custom difficulty, with each setting:
the game then starts it without asking. The presets and the settings' names come from the game files, so they follow
the game's updates and language.

Opening vehicle panels just browses: each vehicle keeps its own setup, and the mission uses the **selected** vehicle's
setup.

## Limits

- User missions are single-player. To play the same thing as a friend, [share](Setups-and-sharing#share-and-import)
  the setup: they import it and create the mission on their own PC.
- Without custom vehicles, the game only opens a user mission with a vehicle you own, and aircraft use the official presets.
- One custom vehicle per type at a time: the last mission you create defines it. Create the mission again after
  creating another one with the same type of vehicle.
- A few scenarios pick their spawn or enemies from your vehicle's nation (Mozdok heli / UCAV, Denmark hydrobase): the
  editor shows their default branch.
- Difficulty: the game's web interface setting isn't offered (WTFTD's in-flight tools need it). The lead marker's
  distance isn't a difficulty setting, a mission can't change it. Checked in game with an aircraft in a single mission;
  tanks, ships and the *Test flight* type aren't checked yet.

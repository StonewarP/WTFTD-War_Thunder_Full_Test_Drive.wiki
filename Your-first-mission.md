**Where:** Vehicles → **Vehicles**, Maps → **Maps**, and the vehicle + map bar at the bottom of those tabs.

A mission is **a vehicle + a map**. Pick them in any order: they meet in the **bottom bar**, which creates the mission.

![The F-14B's panel open, the F-14B and Denmark in the bottom bar](images/your-first-mission-overview.png)

## Step by step

1. **Pick a vehicle.** In **Vehicles**, find it in the grid or the research tree, or type its name in the search box
   (**Ctrl K**), and click it. Its **vehicle panel** opens on the right
   ([Vehicles and research trees](Vehicles-and-research-trees#the-vehicle-panel)).
2. **Set it up** in the panel. Its steps start closed: click one to open it. Each step's line sums up what is set
   (the loadout's name, *2 × belt*, *Stock*, *1 active*...).
   1. **Loadout** - an official preset, or your own pylon by pylon ([Loadouts and pylons](Loadouts-and-pylons)).
   2. **Ammunition** - shells, belts, flares / chaff ([Ammunition](Ammunition)).
   3. **Modifications** - engine, mass, reload, shells... (only with [custom vehicles](Custom-vehicles) on)
      ([Modifications](Modifications)).
   4. **Cheats** - invulnerable, unlimited ammo, targets come back... ([Cheats and in-mission keys](Cheats-and-in-mission-keys)).
   5. **Fuel** - aircraft and helicopters only: the share of the tanks filled at spawn, *As scenario* by default.
      *Unlimited fuel* (Cheats) overrides it.
   6. **Advanced** - **All modifications unlocked** on (*All modifications*) or off (*Stock*).

   The steps are numbered as they show: without custom vehicles there is no Modifications step, and only aircraft and
   helicopters have Fuel. Where and how you start (ground or air, altitude, speed, heading) is set on the map, not here:
   Maps → a map → **Edit on the map** → You.

   ![The steps of the panel, closed, with their summaries](images/your-first-mission-steps.png)

   The **full screen** button (**Full screen: every section at once**), next to *Close*, spreads the panel over the
   window with every step open: the vehicle on the left, the loadout in the middle (all the pylons without scrolling
   sideways), the other steps on the right. The bottom bar hides meanwhile: the panel's own **Select vehicle** is at
   its foot. Esc, the same button (**Back to the side panel (Esc)**) or another tab brings back the side panel; the
   choice is kept for the next vehicle.

   ![The vehicle panel in full screen](images/your-first-mission-full-screen.png)
3. Click **Select vehicle** at the bottom of the panel: the vehicle goes into the bottom bar and the button turns into
   *Vehicle selected*. If the map already in the bar doesn't suit this vehicle, a suitable one takes its place and a
   message says so.
4. **Pick a map.** In **Maps**, click a map: its window lists its variants (scenarios). **Choose** one. The maps that
   suit your vehicle come first, and the **For** *your vehicle* filter shows only them. Each variant says what it is
   made for (*Aircraft*, *Universal*, *Jet*...), where you start (*Ground start* / *Air start*) and whose targets it has
   (*Targets of* a nation). **Edit on the map** opens the [Scenario editor](Scenario-editor) if you want to move, add or
   remove targets, or change where you start.

   Once a variant is chosen, the window shows the map's own settings (**Settings of** the map). They belong to the map:
   they go with any vehicle, and into the variant when you save it ([My maps](Maps#my-maps)).
   - **Enemy units**: *As in the scenario*, *Don't shoot back*, or *Shoot* (targets that hold their fire open fire).
   - **Time of day**: *As scenario*, Day, Morning, Noon, Evening, Dusk, Dawn or Night.
   - **Weather**: *As scenario*, or one of the game's weathers (clear to blind).

   ![The map window of Denmark, its jet variant chosen](images/your-first-mission-map-window.png)
5. Click **Create mission** in the bottom bar. A message says *Mission created* with the file name and its title in the
   game, with **Launch War Thunder** and **Open UserMissions**. The same line stays in the vehicle panel, above its
   buttons, until you close it.
6. Click the game's pill at the top (a red dot and ▶ while the game is closed, *Game closed* on a wide window): a click
   launches War Thunder; it turns green (*Game running*) once the game runs. In the game, open **Single missions → User
   missions** and pick the mission by its title.

## The bottom bar

![The bottom bar with a vehicle and a map](images/your-first-mission-bottom-bar.png)

| Part | What it does |
|---|---|
| **Vehicle** | The selected vehicle. Click it to open its panel (empty: *Choose a vehicle* puts you in the search box), × (**Remove**) to remove it. |
| **Map** | The chosen map variant (or your saved one from [My maps](Maps#my-maps)). Click it to go to Maps, × to remove it. *Not made for this vehicle* warns about a map that doesn't suit it. |
| Gear (**Mission**) | The mission's own settings: mission type, title, file name, description and difficulty. |
| Save (**Save this mission (vehicle + map)**) | Keeps the pair in [My missions](My-missions), to create it again later. Needs a vehicle and a map. |
| **Create mission** | Writes the mission file into the game's `UserMissions` folder. Needs a vehicle and a map. |

The **Mission** window (the gear):

![The Mission window, Realistic picked with the aim prediction on](images/your-first-mission-mission-window.png)

- **Mission type**: *Single mission (recommended)* or *Test flight (original)*.
- **Mission title (shown in game)** and **File name**: automatic until you change them (the grey text is what they will
  be). A custom title only applies to the vehicle and map it was written for.
- **Description**: shown under the mission in the game's list (what to test, what to do...).
- **Difficulty level**: *Chosen in the game at launch* (the game asks, as before), or the game's Arcade, Realistic or
  Simulator. Once one is picked, the settings of the game's *Custom* difficulty window show, filled with the game's
  preset for the kind of vehicle (aircraft, tank or ship): lists (engine control, allowed views, detection distance,
  markers...) and switches (realistic gunnery, stalls, redouts, aim prediction...). Change any of them on its own:
  Realistic with the lead marker (*[HUD] aim prediction*), for example. ● marks a setting changed from the preset,
  **Reset** brings the preset back. Each difficulty keeps its own changes, and a mission saved in
  [My missions](My-missions) keeps them too.

## How it works underneath

WTFTD takes the chosen official scenario from the game files (its targets, triggers and respawn logic), puts your vehicle
and its setup in it, applies the map's settings and your editor changes, and writes a `.blk` mission into
`War Thunder/UserMissions/`. With [custom vehicles](Custom-vehicles) on (the default), it also writes the extra files that
let the game load a vehicle you don't own, with your modifications and pylons. **Preview .blk** in the vehicle panel shows
the mission file before you create it, with those extra files after it.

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

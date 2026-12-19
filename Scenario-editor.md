
**Where:** Maps → a map → **Edit on the map** (on a variant's row, or on a saved variant's).

Move, add or remove allies and enemies on the scenario's real map, choose how they behave, give them routes and waves,
place the game's own set pieces, and set your start. On the flat tactical map, or on **the real level in 3D**.

| A tank test drive: escorts, a route, waves and an asset | A test flight: its template targets, placed in game in the circled zones |
|---|---|
| ![Scenario editor on the Fulda tank test drive](images/scenario-editor-ground.png) | ![Scenario editor on the Afghanistan test flight](images/scenario-editor-air.png) |

## The window

![The toolbar](images/scenario-editor-toolbar.png)

- **Toolbar**:
  - **Select**: the normal mode (select, move, turn).
  - **Add ground**, **Add aircraft**, **Add ship**, **Add asset**: the next click on the map places that kind of unit.
    The hint at the bottom says what a click does (*Click on the map to place a new enemy*…).
  - **×1** (*How many units each click places*, 1 to 20): units placed side by side, facing your start.
  - **Enemy** / **Ally**: the side of the units you add.
  - **Fit**: shows the units you can edit and your start. **Whole map**: shows the whole tactical map.
  - **Zones**: shows the scenario's zones ([below](#zones)).
  - **2D / 3D**: the flat map or the real level in 3D ([below](#the-real-map-in-3d-prototype)).
  - **Scenery**: shows or hides the scenario's scenery and objects (grey markers).
  - **Placeholders** (with their number, only on a map that has some): shows or hides the places a multiplayer mission
    keeps for its players (each brings their own vehicle; the game marks them `dummy_plane`) and the game's other dummy
    objects. Hidden by default and not editable: nothing appears there in a solo mission.
  - **Paste** (after a copy): the copied units follow the pointer until a click drops them (Esc cancels).
  - **Reset**: takes every change out (Cancel still brings them back).
- **Side panel**: the selected unit's settings (or, with nothing selected, a hint and [Vehicles by BR](#vehicles-by-br)),
  then **Units**: the scenario's units you can edit and those you added, under **Enemies** and **Allies** with their
  count. ● marks a unit you changed, + one you added; *template* and *placed in game* mark the game's template units
  ([below](#units-of-the-games-templates)).
- **Legend** (bottom right): the colours of **You**, **Enemies**, **Allies** and **Scenery / objects**.
- **Done** keeps your changes; **Cancel** puts the map back as it was when the editor opened. The title bar counts your
  changes (*{n} change(s)*), and so does the variant's **Edit on the map** button.

## Moving around

| Action | How |
|---|---|
| Select | Click a unit (on the map or in the list: the map brings it into view) |
| Select several | Ctrl / Shift + click, Shift + drag an area, or Ctrl+A for all |
| Move | Drag the unit(s) |
| Turn | Drag a selected unit's arrow, or use its **Heading** slider. Several selected turn together |
| Copy / paste / duplicate | Ctrl+C / Ctrl+V (pastes under the pointer) / Ctrl+D |
| Remove | Del (again on a removed unit: puts it back) |
| Deselect | Esc, or a click on the map itself |
| Move the map | Drag it, or **Z Q S D** on a French keyboard, **W A S D** on an English one |
| Zoom | Mouse wheel |
| Actions | **Right click** on a unit, on the selection, on your start, on a zone or on the map |

A tip names whatever is under the pointer: the unit, its side, its name in the scenario, *template*.

| Right click on a unit | Right click on the map |
|---|---|
| ![The unit menu](images/scenario-editor-menu-unit.png) | ![The map menu](images/scenario-editor-menu-map.png) |

- On a unit: **Configure · Armament** (its loadout), **Enemy** / **Ally**, its movement (*As scenario* or *Free (AI)*,
  *Stays still*, *Hunts me* or *Escorts me*), **Copy**, **Duplicate**, **Back to its place** (once moved), **Remove from
  the mission** or **Put it back** (**Delete** for an added unit). On several: their side, **Copy**, **Duplicate**,
  **Put it back**, **Remove**, **Deselect**.
- On your start (aircraft): **On the ground** / **In the air**, and **Back to stock** (once changed).
- On the map: **Paste here** (after a copy), **Add a ground unit here**, **Add an aircraft here**, **Add a ship here**,
  **Add an asset here**, **Start here**, **Centre the map here**, **Fit**, **Whole map**. On a moved zone: **Back to stock ·
  Zone** too.

## Your start (You)

![Your start for an aircraft: On the ground or In the air, altitude, speed, heading](images/scenario-editor-start.png)

Drag your marker (**You**), or right click → **Start here**, or select it and set:

- **Start** (aircraft and helicopters): **On the ground** or **In the air**. Dragging the marker keeps the start you
  have: switch it here.
- In the air: **Altitude (above sea level) (m)** and **Speed (km/h)**. On the ground: **Height (m)**, above sea level.
- Under a height, *Ground here: {h} m* (and *{h} m above the ground* in the air) when the map has a heightmap;
  **Put on the ground** sets the height to the ground's.
- **Heading**: the slider (0° = north, with N, NE, E…), or drag the arrow's tip on the map.
- **Back to stock** (once changed): back to the scenario's start.

Your start holds even when the scenario's templates respawn you in a zone of theirs, after a crash too. On test flights,
an air start moves and turns the scenario's own start zone: you spawn there straight away, no jump. On ground starts
you're parked on a runway of your own (test flights) or the scenario's respawn point follows you (tank test drives).

The editor shows where the scenario really spawns you: *The scenario spawns you on this runway (dashed line), whatever
the position written in the mission*, or *The scenario places you here when the mission starts*; once you've moved it,
*Moved: the scenario's runway / start point is no longer used.* It shows the units the scenario teleports at start too
(*The scenario moves this unit here when the mission starts*) and those that respawn elsewhere (*When destroyed, it
respawns at the circled point*).

## Units

Select a unit to set:

![An added allied tank: side, heading, count, fire, movement, height](images/scenario-editor-unit.png)

- **Side**: **Enemy** or **Ally**.
- **Heading**: the slider, or drag the arrow on the map.
- **Count** (1 to 12): vehicles in the unit.
- **Fire**: **As scenario** (the scenario's own units), **Attacks**, **Returns fire** or **Never shoots**.
- **Movement**:
  - **As scenario** (the scenario's units) or **Free (AI)** (added units): left to the game's AI. On a
    [ground battle map](Ground-battle-maps) an added tank drives to the nearest capture zone at its top speed (or the
    **Speed** you set), finding its way round buildings and slowing down to stop in the zone, then on to the nearest zone
    its side doesn't hold, and stays once its side holds all three. Elsewhere it stays where it is: give it a **Route**;
  - **Stays still** (not aircraft): frozen in place;
  - **Hunts me** (enemies): comes after you;
  - **Escorts me** (allies): *Follows you around and engages enemies on its way*;
  - **Route**: follows points you draw ([below](#routes)).
- **Wave** and **After the last wave** (enemies, [below](#waves-of-enemies)).
- **When destroyed** (added tanks, enemies and allies, not in a wave): **Stays destroyed** or **Comes back at its start**,
  with **After (s)**, the delay (20 s by default). It reappears where it started and drives its route again (to the
  zones on a ground battle map, or the one you drew). Works on several tanks selected at once.
- **AI shooting**: how this unit shoots ([below](#how-ai-units-shoot)).
- **Altitude (above sea level)** (aircraft, with **Speed (km/h)** for added ones), or **Height (m)** (ground units added
  or moved), with the ground's height under it and **Put on the ground**.
- **Vehicle**:
  - **All vehicles**: every vehicle of the unit's kind, with pictures, sorted by battle rating, including non-playable
    units (the S-300 launcher and its radars, carriers, trains, transports…). **Search a vehicle…**, and the Vehicles
    menu's filters: **Nations**, **Rank**, **Battle rating** (in the mode chosen in the Vehicles menu), **Type**,
    **Reset filters**. *{n} vehicles* counts them.
  - **My vehicles**: one of your saved vehicles of that kind ([My vehicles](Setups-and-sharing)), its loadout included.
  - **Objects** (added ground units): AA guns, trucks, tanks, buildings, radars and infantry from the game's own units.
- **Armament**: *Default (the game's)* or the unit's own loadout; **Configure** opens the unit in the vehicle panel
  ([Loadouts and pylons](Loadouts-and-pylons#ai-units-loadouts)); the arrow (**Back to stock**) puts the default back.
- **Skin** (when you have one for the unit's vehicle): one of your `UserSkins` skins made for it, or **The game's
  camouflage**. Another vehicle drops it; **Copy** keeps it. Yours is in the vehicle panel's **Advanced** step
  ([Mods](Mods#skins-in-your-missions)).
- **Back to its place** (a moved scenario unit), **Copy**, **Duplicate**, **Remove from the mission** (a scenario unit:
  **Put it back** undoes it) or **Delete** (an added unit).

![The vehicle picker: filters, the vehicles found, Armament and the unit's buttons](images/scenario-editor-vehicle-picker.png)

### Units of the game's templates

Units from the game's templates (the test flights' targets) can't be moved. You can remove them, freeze them (**Stays
still**), make them passive (**Never shoots**), make them attack (**Attacks**) or hunt you, and for some of them change
their vehicle (*the mission then declares that template's units itself*). Units the scenario places only while the
mission runs (often at random among several zones) are listed as *placed in game*: selected, the zones they may appear
in are circled on the map (*Where it may appear: {n} zone(s), circled on the map*).

## Several units

![Three tanks selected: what they share, changed for all at once](images/scenario-editor-multi.png)

With several units selected (Ctrl / Shift + click, Shift + drag, Ctrl+A), the panel says *{n} units selected* with
their vehicles, and changes them all at once: **Side**, **Heading**, **Count**, **Fire**, **Movement** (*Hunts me:
enemies only · Escorts me: allies only · Stays still: not aircraft*), **Route**, **Wave**, **Altitude (above sea level)**
and **Speed (km/h)** of aircraft, **Vehicle**, [Vehicles by BR](#vehicles-by-br) for the selection, then **Copy**, **Duplicate**, **Put it
back**, **Remove** and **Deselect**. A value they don't share reads *Mixed*.

## Vehicles by BR

![Vehicles by BR open, with nothing selected, above the list of units](images/scenario-editor-vehicles-by-br.png)

Gives units a vehicle of their own kind (fighter, bomber, tank, SPAA…) at the closest battle rating. With nothing
selected it's under the hint at the top of the panel; with several units selected, under their settings.

- **BR**: **My vehicle (BR …)** (the vehicle you picked) or **Choose a BR** (a slider).
- **Nations**: tick one, several or none (**All nations**): several are used in turn.
- **Fire**: **As scenario** or **Attacks**: *The test flights' and test drives' targets are passive: Attacks makes them
  fire at you*. Enemy aircraft then hunt you too.
- **Apply to** (nothing selected): **Enemies**, **Allies** or **All**.
- **Apply ({n} units)** changes them.

With **My vehicle**, those units **follow your vehicle**: take another one and they get vehicles near its BR (when the
editor opens and when the mission is created). **Stop following**, or a vehicle picked by hand, ends it. It only picks
vehicles of the research trees that fire on their own (not a SAM battery's radar or launcher). Template units the
mission can't carry keep theirs.

## Fill with AI

On a [ground battle map](Ground-battle-maps) or an [air battle map](Maps#whats-in-the-maps-tab), with nothing
selected, **Fill with AI** fills both sides as in a real battle, on the map's multiplayer spawn points, with vehicles
near the BR of **Vehicles by BR** above (yours by default), on **Free (AI)**:

- **Allies** and **Enemies**: how many on each side.
- **Back after (s)**: they come back at their start that long after being destroyed (0: they stay destroyed).
- Ground: **Spacing (m)**, the least distance between two tanks of a side at the start (0: the game's spawn points as
  they are, about 15 m apart); **Room round the spawns (m)**, how far from them the spacing may put tanks; **Only where
  the game's AI drives**: on, the ground of the map's AI routes, 4 m from walls (built-up maps leave little of it); off,
  any point in reach, which may be in a building, water or on a steep slope.
- Air: **Bombers a side**, how many of each side's aircraft are bombers or attack aircraft (on their own spawn,
  higher up); the others are fighters. Fighters attack the other side's planes, bombers and attack aircraft its bases.
- **Fill** places them: *{a} allies and {e} enemies placed on the multiplayer spawns, near BR {br}*. Filling again
  replaces them; the units you placed by hand stay.

A side's spawns are taken in turn, every spawn area of that side (Abandoned Factory has two a side, 390 m apart), so
both sides spread out as in the game.

## Routes

![A T-62 on a route that goes round again, in the first wave](images/scenario-editor-route-wave.png)

1. Select one or more units that can drive or fly (not template units) and set **Movement → Route**.
2. **Draw** (it becomes **Finish**): click on the map to add points (up to 40); drag a point to move it; right click or
   Esc to finish. *Points: {n}* counts them. The cross (**Remove the last point**, or Del while drawing) and the bin
   (**Clear the route**) take them back.
3. Set its **Speed (km/h)** (30 for tanks, 50 for trucks, 40 for ships, the aircraft's own speed for aircraft) and **At
   the end**: **Stops** or **Goes round again**.

Several units selected share the route: a convoy that keeps the gaps of its start.

## Waves of enemies

Give enemies a **Wave** number (1 to 9, **None** by default). The lowest wave is there at the start; each next one comes
when the one before is destroyed, with a *Wave {n}* message on screen. **After the last wave**: **Nothing more** or
**First wave again**. The *Targets come back* cheat leaves waves alone, since a wave only ends when it is destroyed. The
map shows each unit's wave number on its marker.

## How AI units shoot

**AI shooting** sets how an AI unit fires, with the values the game's own missions use. With nothing selected it is
**AI shooting (whole map)**: every AI unit of the map, allies and the templates' units too; selected, a unit gets its
own, which wins over the map's. Each value left empty keeps the game's own:

- **Accuracy (0-1)** and **Fire rate (0-1)**: the game's missions mostly make units weaker this way (accuracy 0.1);
- **Changes target every (s)** (the game's missions: 5 s);
- **Time to find its aim (s)** (the game's missions: 10 s);
- **Fires only at what it sees**: **Game's**, **Yes** or **No**.

The settings are given at the mission's start, and again to a wave when it comes in. A unit fires only at what it can
see: one behind a rise (a firing range's berm) stays silent, whatever its settings.

## Assets

![An asset: side, heading and the asset list searched for "camp"](images/scenario-editor-assets.png)

**Add asset** places the game's own set pieces, about 500 of them, from a crate to a whole camp or an airfield, as its own
missions place them (crates, barricades, trenches, tents, camps, airfields). Selected, an asset has a **Side**, a
**Heading** and the **Asset** list (**Search an asset…**), then **Copy**, **Duplicate** and **Delete**. They stand on the
3D map too.

## Zones

![Zones shown: the battle area and a zone the scenario brings its tanks into, selected](images/scenario-editor-zones.png)

**Zones** shows the scenario's zones at their real size, coloured by side: those its scripts use (to spawn, respawn or
send units) are highlighted. A marker shows the vehicles the scenario brings into a zone whatever the setting. Select a
zone to see what it holds: *The scenario brings these units here…* with pictures, or whether its scripts use it. Drag it
(or type its **X** and **Z**) to move it: what the game puts there moves with it; **Back to stock** puts it back. Ground battle
maps always show their capture zones, the enemy spawn and the battle area
([Ground battle maps](Ground-battle-maps)).

## The real map in 3D (prototype)

![The Fulda test drive in 3D, with its route and units](images/scenario-editor-3d.png)

The **2D / 3D** switch turns the flat map into the level read from your own game: the relief of the whole level, air maps
included, the ground in its real colours, water, buildings, bridges, walls, trees with their leaves, your units as their
real models and the zones as volumes. Add, select, move and turn units as on the flat map; **right drag** turns the view,
the **wheel** zooms, the move keys move along the view. The relief and the ground take a few seconds, the objects of a big
level about a minute (*Reading the map's objects...*, then *Objects {n}/{total}*), and you can work meanwhile. See
[3D views](3D-views).

## How it works underneath

The editor reads the scenario's own mission from the game database and follows its scripts across its whole import chain,
to show units where they really appear. Your changes are written into the mission WTFTD creates: units, their orders
(attack, hunt, escort, routes) and mission triggers that keep them (hunting orders repeated every 10 seconds, template
units made to attack every 3 seconds, each wave brought 5 seconds after the one before is destroyed). A **Free (AI)**
tank on a ground battle map gets a route to its nearest zone and, for each zone, a trigger that looks every 5 seconds
whether it is there and its side holds it, then gives it the route to the next zone its side doesn't hold
(`unitSetRoute`). Tanks you add collide with you, see walls and crush what they can (`ignoreCollisions`,
`ignoresObstaclesAfterTime`, `movementTraceRI`, `destroyRIByCollision`), sent again every 3 seconds because the battle
undoes them. A tank coming back is brought by `unitRespawn` into a zone at its start, and its route is given back 1 s
later with `unitSetRoute` (the game doesn't drive a respawned unit's route again). The game's templates
keep their own scripts; units of a template the scenario imports directly are declared by the mission itself when you
change one. Heights come from the level's heightmap (`levels/<map>.bin`). Your edits go with the mission's map (whatever the vehicle),
and into a saved variant ([My maps](Maps#my-maps)).

## Limits and what's checked in game

- Checked in game: your start (air and ground, no jump, after a crash too), moved zones, template units given another
  vehicle, *Attacks* on template units, *Hunts me* for added and template aircraft, AI loadouts, **AI shooting**'s
  accuracy (the map's and a unit's: at 0 they miss, at 1 they hit), **Free (AI)** tanks on a ground battle map (to their
  zone, on to the next one, round the walls, solid).
- **Not checked in game yet**: **routes**, **waves**, **assets**, **AI shooting**'s other values (and template units the
  game's scripts bring in later may not keep it), the non-playable units and objects (S-300, carriers,
  trains, AA guns, infantry…).
- Assets: about 40 of the 500 have nothing to show on the 3D map and keep their marker; their trees have no leaves; a very
  large one (an airfield holds up to 5,000 objects) may slow the view. Their side, enemy by default, may make them targets in
  game.
- Units of nested templates (the bases' AA) keep their vehicle.
- Older air maps have no heightmap: heights there are estimated (from the nearest unit) until you open them in 3D, whose
  relief comes from the level's ground mesh. Raise a unit if it spawns underground.
- 3D zones: a sphere's or a cylinder's size is read as its radius and a cylinder's height as centred on its point, which
  wasn't checked in game. A zone you move keeps its altitude.

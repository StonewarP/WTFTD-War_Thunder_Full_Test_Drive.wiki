# Scenario editor

**Where:** Maps → a map → **Edit on the map**.

Move, add or remove allies and enemies on the scenario's real map, choose how they behave, give them routes and waves,
place the game's own set pieces, and set your start. On the flat tactical map, or on **the real level in 3D**.

| Scenario editor on the real map, with ground heights | Test flight: your start and the scenario's targets |
|---|---|
| ![Scenario editor](https://raw.githubusercontent.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/main/docs/screenshots/05-editor.png) | ![Air scenario](https://raw.githubusercontent.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/main/docs/screenshots/06-editor-air.png) |

## The window

- **Toolbar**: **Select**, **Add ground**, **Add aircraft**, **Add ship**, **Add asset**, how many units each click places
  (×1 to ×20), the side of new units (**Enemy** / **Ally**), **Fit** / **Whole map**, **Zones**, the **2D / 3D** switch,
  **Scenery**, **Paste**, **Reset**.
- **Side panel**: the selected unit's settings, then the list of **Units** (You, Enemies, Allies, Scenery / objects).
- **Done** keeps your changes; **Cancel** puts the map back as it was when the editor opened. The title bar counts your
  changes.

## Moving around

| Action | How |
|---|---|
| Select | Click a unit (on the map or in the list) |
| Select several | Ctrl / Shift + click, or Shift + drag an area |
| Move | Drag the unit(s) |
| Turn | Drag a selected unit's arrow, or use its **Heading** slider. Several selected turn together |
| Copy / paste / duplicate | Ctrl+C / Ctrl+V (pastes under the pointer) / Ctrl+D |
| Remove | Del |
| Move the map | Drag it, or **Z Q S D** on a French keyboard, **W A S D** on an English one |
| Zoom | Mouse wheel |
| Actions | **Right click**: on a unit (loadout, side, movement, copy, duplicate, remove); on the map (*Paste here*, *Add a ground unit / an aircraft / a ship / an asset here*, *Start here*, *Centre the map here*) |

A click on the map itself clears the selection. A tip names whatever is under the pointer.

## Your start (You)

Drag your marker, or set it under **You**: **On the ground** or **In the air**, **Height** (above sea level), speed and
**Heading** (or drag the arrow's tip). Ground units are put **on the ground** using the map's heightmap (*Put on the
ground*). Your start holds even when the scenario's templates respawn you in a zone of theirs, after a crash too. On test
flights, an air start moves and turns the scenario's own start zone: you spawn there straight away, no jump. On ground
starts you're parked on a runway of your own (test flights) or the scenario's respawn point follows you (tank test drives).

The editor shows where the scenario really spawns you (*The scenario spawns you on this runway*), the units it teleports
and its zones.

## Units

Select a unit to set:

- **Side**: Enemy or Ally. **Vehicle**: any vehicle of its kind, with pictures and the Vehicles tab's filters (nations,
  rank, BR and its mode, type), including non-playable units (the S-300 launcher and its radars, carriers, trains,
  transports…), or one of **My vehicles** (its saved loadout included). The **Objects** tab places AA guns, trucks,
  buildings, radars and infantry.
- **Count**.
- **Fire**: *Attacks*, *Returns fire*, *Never shoots*, or *As scenario*.
- **Movement**: *Stays still* (not aircraft), *Hunts me* (enemies), *Escorts me* (allies: follows you around and engages
  enemies on its way), *Free (AI)*, or *Route* (below).
- **Armament**: *Default (the game's)* or *Own loadout*: **Configure** opens the unit in the vehicle panel
  ([Loadouts and pylons](Loadouts-and-pylons#ai-units-loadouts)).
- **Wave** (enemies, below).
- **Remove from the mission** / **Put it back**; **Back to its place**.

Units from the game's templates (the test flights' targets) can't be moved, but you can change their vehicle, remove them,
freeze them, make them passive, make them attack or hunt you. Units the scenario places only while the mission runs (often
at random among several zones) are listed as *placed in game*, with the zones they may appear in circled.

## Vehicles by BR

Gives every enemy, ally or selected unit a vehicle of its own kind (fighter, bomber, tank, SPAA…) at the battle rating
closest to **My vehicle (BR …)** or to a BR you choose, from the **Nations** you tick (one, several or all, in turn).
**Apply** changes them. With your vehicle's BR, those units **follow your vehicle**: take another one and they get
vehicles near its BR (when the editor opens and when the mission is created); **Stop following**, or a vehicle picked by
hand, ends it. It only picks vehicles that fire on their own (not a SAM battery's radar or launcher). With *Fire: Attacks*,
the passive targets of test flights and test drives fire at you, and enemy aircraft also hunt you.

## Routes

1. Select one or more units and set **Movement → Route**.
2. **Draw**: click on the map to add points; drag a point to move it; right click or Esc to finish. **Remove the last
   point**, **Clear the route**.
3. Set its speed and **At the end**: *Stops* or *Goes round again*.

Several units selected share the route: a convoy that keeps the gaps of its start.

## Waves of enemies

Give enemies a **Wave** number. The lowest wave is there at the start; each next one comes when the one before is
destroyed. **After the last wave**: *Nothing more* or *First wave again*. The *Targets come back* cheat leaves waves alone,
since a wave only ends when it is destroyed.

## Assets

**Add asset** places the game's own set pieces, about 500 of them, from a crate to a whole camp or an airfield, as its own
missions place them (crates, barricades, trenches, tents, camps, airfields). **Search an asset…** finds one. They stand on
the 3D map too.

## Zones

**Zones** shows the scenario's zones at their real size, coloured by side: those its scripts use (to spawn, respawn or
send units) are highlighted, and each says what the scenario puts there, with pictures. A zone can be moved: what the game
puts there moves with it. Ground battle maps show the capture zones, the enemy spawn and the battle area.

## The real map in 3D (prototype)

The **2D / 3D** switch turns the flat map into the level read from your own game: the relief of the whole level, air maps
included, the ground in its real colours, water, buildings, bridges, walls, trees with their leaves, your units as their
real models and the zones as volumes. Add, select, move and turn units as on the flat map; **right drag** turns the view,
the **wheel** zooms. The relief and the ground take a few seconds, the objects of a big level about a minute
(*Reading the map's objects…*), and you can work meanwhile. See [3D views](3D-views).

## How it works underneath

The editor reads the scenario's own mission from the game database and follows its scripts across its whole import chain,
to show units where they really appear. Your changes are written into the mission WTFTD creates: units, their orders
(attack, hunt, escort, routes) and mission triggers that keep them (orders repeated every few seconds, waves started when
the one before is destroyed). The game's templates keep their own scripts; units of a template the scenario imports
directly are declared by the mission itself when you change one. Heights come from the level's heightmap
(`levels/<map>.bin`).

## Limits and what's checked in game

- Checked in game: your start (air and ground, no jump, after a crash too), moved zones, template units given another
  vehicle, *Attacks* on template units, *Hunts me* for added and template aircraft, AI loadouts.
- **Not checked in game yet**: **routes**, **waves**, **assets**, the non-playable units and objects (S-300, carriers,
  trains, AA guns, infantry…).
- Assets: about 40 of the 500 have nothing to show on the 3D map and keep their marker; their trees have no leaves; a very
  large one (an airfield holds up to 5,000 objects) may slow the view. Their side, enemy by default, may make them targets in
  game.
- Units of nested templates (the bases' AA) keep their vehicle.
- Older air maps have no heightmap: heights there are estimated (from the nearest unit) until you open them in 3D, whose
  relief comes from the level's ground mesh. Raise a unit if it spawns underground.
- 3D zones: a sphere's or a cylinder's size is read as its radius and a cylinder's height as centred on its point, which
  wasn't checked in game. A zone you move keeps its altitude.

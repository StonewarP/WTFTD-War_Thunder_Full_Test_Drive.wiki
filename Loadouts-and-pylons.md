
**Where:** vehicle panel → **Loadout** (step 1).

Pick one of the game's official presets, or fill each pylon yourself with any weapon of the game - including nuclear
bombs, the missiles of ground vehicles and ships, guns, and [your own weapons](My-weapons).

The pictures show the panel in full screen (the panel's expand button, *Full screen: every section at once*): the
loadout gets a column of its own. In the side panel, click **Loadout** to open the step.

## Official presets

![The Loadout step of an F-14B: rows are the official presets, columns the pylons](images/loadouts-and-pylons-presets.png)

The loadout grid is laid out like the game's: **rows are the official presets, columns the pylons**, with the weapons'
game icons. Click a row to use it (the row turns gold, and the step's summary shows its name). Hover a cell to read
what it carries, with the [Weapons](Weapons) page's values for each weapon (its guidance, badges and the columns of its
kind), and the radar cross-section it adds when the game gives one (*+0.05 m² to the RCS*, the F-35's external stores).

Aircraft that only have the game's fixed presets (most low-BR aircraft) show them as a grid laid out like the hangar
(13 columns, heaviest weapons in the middle). Preset names read like the game's (`SC50 ×4`).

![Fixed presets of a Bf 109 E-3, laid out like in the hangar](images/loadouts-and-pylons-fixed.png)

Ships, boats and other vehicles without pylons list their presets as cards, with their weapons. A preset that normally
needs a modification says so (*Normally requires …*). A vehicle with one loadout only says *This vehicle has a single
loadout.*

![A destroyer's presets: torpedoes, depth charges, and the modification each one normally needs](images/loadouts-and-pylons-ship.png)

## Custom loadout (pylon by pylon)

Needs [custom vehicles](Custom-vehicles) (on by default) and a vehicle with weapon slots. Without custom vehicles the
step says so, and every official preset stays available.

![Custom loadout of an F-14B: the Custom row on top, two saved loadouts under it, the save bar above](images/loadouts-and-pylons-custom.png)

1. Turn on **Custom loadout (pylon by pylon)**: a *Custom* row appears at the top, a copy of the preset you had.
2. Click a preset row to copy that preset into your custom loadout, as a starting point.
3. Click a pylon of the *Custom* row and choose what it carries (see the weapon list below).
4. Or **drag** a weapon from any row onto a pylon of the *Custom* row to copy it there. Hold **Ctrl** while dropping to
   swap two pylons of the *Custom* row. A weapon that isn't an option of the pylon it lands on goes there as a
   non-standard weapon; an option holding several weapons (a tank with bombs) only goes where the same weapons are offered.

On the grid, a non-standard weapon is underlined in blue, one of [My weapons](My-weapons) in gold with a ★, a number
gives a count above 1, and **!** marks a warning. With a saved loadout loaded, the *Custom* row takes its name, and the
saved row has a gold bar on its left.

The step's summary then says *Custom (n pylons)*, or the name of the saved loadout you're editing.

### The weapon list of a pylon

![The weapon list of pylon 2: filter, Non-standard weapons, categories, My weapons, then the pylon's own options](images/loadouts-and-pylons-picker.png)

It opens right under the *Custom* row and stays in view when the pylons scroll sideways.

- **Pylon n** names the pylon; the **×** closes the list.
- **Count** (1 to 8): how many of a non-standard weapon the pylon carries.
- **Empty** leaves the pylon empty.
- **Filter weapons…** narrows the list by name.
- **Non-standard weapons** adds every weapon of the game to the list (see below).
- The categories narrow the list: **All**, **Air-to-air · IR**, **Air-to-air · radar**, **Surface-to-air missiles**,
  **Air-to-ground missiles**, **Anti-tank missiles**, **Rockets**, **Bombs**, **Guided bombs**, **Nuclear**,
  **Torpedoes**, **Mines**, **Drop tanks**, **Targeting pods**, **Guns & cannons**. Only those with something to offer
  are shown.
- **★ My weapons** holds your own modified weapons ([My weapons](My-weapons)), marked *Mine*; a ☢ marks one with a
  nuclear charge.
- **From your vehicle packages**: the weapons brought by the vehicle packages you installed ([Mods](Mods)), for any
  pylon, named by their package.
- Then the pylon's own options, marked *standard*, and the other weapons of the game with their guidance (*IR*,
  *Radar*, *Laser*, *TV / IR*, *Command*, *GPS / INS*). Each category shows 12 of the game's other weapons (80 with a
  filter or a category) and says how many more there are.

### Saved loadouts

Above the pylon grid:

- **Save** keeps the *Custom* row under a name (*Name of this loadout*). On a saved loadout, it saves its changes.
- **+ New** adds another loadout, starting as a copy of the *Custom* row.
- **Rename** and the bin act on the loadout being edited (**Undo** in the message brings a deleted one back).
- *not saved* shows while the *Custom* row isn't a saved loadout yet, *modified* while a saved one has unsaved changes.

Saved loadouts are rows of the grid, under the *Custom* row, marked ☆. Click one to load it into the *Custom* row
(unsaved changes there come back with *Undo*), or drag its pylons onto the *Custom* row. They need custom vehicles too.

They are kept in `user/loadouts.json`, apart from [My vehicles](Setups-and-sharing). A mission always uses the *Custom*
row.

### Non-standard weapons

Turn on **Non-standard weapons** in a pylon's list to mount any of the game's ~2,400 air weapons on any pylon:
missiles, bombs, rockets, torpedoes, pods, and **nuclear bombs** (RN-28, RN-40, B61, AN-52, KB-1, RDS-4, RDS-37). It also
offers:

- the **missiles and rockets of ground vehicles and ships** (S-300, Pantsir, Aster, Smerch…), rewritten as an aircraft's
  weapon in a file of their own;
- **every gun of the game**. An aircraft without pylons gets one, at its gun's muzzle.

A warning mark (**!** in the list and on the pylon, ⚠ under the grid) shows when the aircraft lacks what the weapon needs: no radar-guided
weapon for a radar missile, no laser designator for a laser-guided weapon (add a targeting pod), no missile guidance
system for a command-guided missile, no TV / IR guided weapon for a TV or IR one.

![Surface-to-air missiles offered to an F-14B, the command-guided ones with a warning](images/loadouts-and-pylons-picker-sam.png)

Under the grid, the custom loadout is listed pylon by pylon: the official options as they are, the others marked
*non-standard*, *Mine* or with their package's name, and the warnings in full.

![The custom loadout pylon by pylon, with a non-standard weapon's warning](images/loadouts-and-pylons-summary.png)

### Fixed-preset aircraft

For aircraft with fixed presets only, **Custom loadout (pylon by pylon)** switches the grid to one column per attachment
point found in the aircraft's presets: mix the official weapons, or put any weapon of the game on a point. It's written
as a preset of plain weapons, like the game's own.

![Bf 109 E-3 custom loadout: R4M rockets on point 1, SC50 bombs on the others](images/loadouts-and-pylons-fixed-custom.png)

## AI units' loadouts

In the [Scenario editor](Scenario-editor), **Configure** on an AI unit opens it in the vehicle panel under the banner
*AI unit's loadout*: choose its weapons and ammo as for your own vehicle (only the Loadout and Ammunition steps), then
**Apply to the unit**, or **Cancel**. An AI aircraft with custom pylons gets a custom aircraft of its own.

![An F-16A as an AI unit's loadout: the banner on top, Cancel and Apply to the unit at the bottom](images/loadouts-and-pylons-ai-unit.png)

## How it works underneath

Official presets are written into the mission as the game's own. A custom loadout is written by the
[custom vehicle](Custom-vehicles) files: a new weapon preset (`wtftd_custom`) with your weapons on the vehicle's slots,
each pylon weapon marked to fire **one pylon at a time**, as the game's own presets do. Ground missiles get an aircraft
version in a new file; a missile with two models is folded on the pylon and unfolded in flight. Nothing replaces a game
file.

## Limits and what's checked in game

- Checked in game: custom loadouts on fixed-preset aircraft (Fw 190 A-5/U2 mix, Bf 109 E-3 with rockets), AI aircraft
  with a custom loadout (Rafale), nuclear charges and modified weapons on an F-14B, and the **Aster-30** on a pylon.
- **Not checked in game yet**: the other ground and ship missiles on pylons (S-300, Pantsir, CAMM, IRIS-T SLM…), guns on
  pylons, an aircraft without pylons firing from its muzzle.
- A ground missile made of several parts (Aster-30, CAMM, Pantsir…) on a pylon: in flight its parts sit inside each other,
  its fins stay folded and its booster stays on. The game only sets them right when a launcher fires it.
- A missile whose model holds its launch tube (Aster-30, IRIS-T SLM, CAMM…) hangs without tube and covers (Aster-30
  checked, the others not).
- Without custom vehicles, aircraft use the official presets only.
- 3D views don't show weapons on pylons.

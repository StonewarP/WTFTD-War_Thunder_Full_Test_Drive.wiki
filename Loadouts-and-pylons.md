
**Where:** vehicle panel → **Loadout** (step 1).

Pick one of the game's official presets, or fill each pylon yourself with any weapon of the game - including nuclear
bombs, the missiles of ground vehicles and ships, guns, and [your own weapons](My-weapons).

![Pylon editor: your own weapons next to the game's](https://raw.githubusercontent.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/main/docs/screenshots/03-pylons.png)

## Official presets

The loadout grid is laid out like the game's: **rows are the official presets, columns the pylons**, with the weapons'
game icons. Click a row to use it. A preset that normally needs a modification says so (*Normally requires …*).

Aircraft that only have the game's fixed presets (most low-BR aircraft) show them as a grid laid out like the hangar
(13 columns, heaviest weapons in the middle). Preset names read like the game's (`SC50 ×4`).

## Custom loadout (pylon by pylon)

Needs [custom vehicles](Custom-vehicles) (on by default) and a vehicle with weapon slots.

1. Turn on **Custom loadout (pylon by pylon)**: a *Custom* row appears.
2. Click a row to copy that preset into your custom loadout, as a starting point.
3. Click a pylon of the *Custom* row and choose what it carries: the list opens right under the *Custom* row and stays in
   view when the pylons scroll sideways. **Filter weapons…** and the weapon categories (air-to-air IR and radar,
   surface-to-air, air-to-ground, anti-tank, rockets, bombs, guided bombs, nuclear, torpedoes, drop tanks, targeting
   pods…) narrow the list.
4. **My weapons** in that list holds your own modified weapons ([My weapons](My-weapons)).
5. Or **drag** a weapon from any row onto a pylon of the *Custom* row to copy it there. Hold **Ctrl** while dropping to
   swap two pylons of the *Custom* row. A weapon that isn't an option of the pylon it lands on goes there as a
   non-standard weapon; an option holding several weapons (a tank with bombs) only goes where the same weapons are offered.

The panel's summary then says *Custom (n pylons)*.

### Several custom loadouts

Above the pylon grid:

- **Save** keeps the *Custom* row under a name; **New** adds another one, starting as a copy of the *Custom* row.
- **Rename** and the bin act on the loadout being edited. *modified* shows until its changes are saved.
- Saved loadouts are rows of the grid, under the *Custom* row. Click one to load it into the *Custom* row (unsaved
  changes there come back with *Undo*), or drag its pylons onto the *Custom* row.

They are kept in `user/loadouts.json`, apart from [My vehicles](Setups-and-sharing). A mission always uses the *Custom*
row.

### Non-standard weapons

Turn on **Non-standard weapons** to mount any of the game's ~2,300 air weapons on any pylon: missiles, bombs, rockets,
torpedoes, pods, and **nuclear bombs** (RN-28, RN-40, B61, AN-52, KB-1, RDS-4, RDS-37). It also offers:

- the **missiles and rockets of ground vehicles and ships** (S-300, Pantsir, Aster, Smerch…), rewritten as an aircraft's
  weapon in a file of their own;
- **every gun of the game**. An aircraft without pylons gets one, at its gun's muzzle.

A warning shows when the aircraft lacks what the weapon needs: no radar for a radar missile, no laser designator for a
laser-guided weapon (add a targeting pod), no missile guidance system, no TV / IR guided weapon.

### Fixed-preset aircraft

For aircraft with fixed presets only, the custom loadout switches the grid to one column per attachment point found in
the aircraft's presets: mix the official weapons, or put any weapon of the game on a point. It's written as a preset
of plain weapons, like the game's own.

## AI units' loadouts

In the [Scenario editor](Scenario-editor), **Configure** on an AI unit opens it in the vehicle panel (*AI unit's
loadout*): choose its weapons and ammo as for your own vehicle, then **Apply to the unit**. An AI aircraft with custom
pylons gets a custom aircraft of its own.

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

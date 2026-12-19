**Where:** Weapons → **My weapons**, and **Modify** on a row of the Weapons tab.

Your own versions of the game's missiles, bombs, rockets and torpedoes: more explosive, more thrust, more G, a nuclear
charge… on your pylons and on AI aircraft. Single-player missions only, with [custom vehicles](Custom-vehicles).

![My weapons: an R-73 with everything doubled and two seeker values, a 10-tonne Mk 82, a nuclear AIM-9M and an absurd one](images/my-weapons-list.png)

## The list

Each weapon shows its name (☢ for a nuclear charge), **Based on** the game's weapon, and what changed, value by value
(*Max G 30 → 100 G*, *+2 advanced* for the Advanced tab's values).

- **Edit** opens it in the editor again.
- The share icon shares it as a code or a `.wtftd` file; **Share all**, at the top, shares the whole list
  ([Setups and sharing](Setups-and-sharing#share-and-import)).
- **Import**, at the top, takes the weapons a friend shared: they go at the top of the list. A weapon your game's
  data doesn't have isn't imported (update the game data in Settings).
- The bin deletes it at once.

## Make a weapon

1. In **Weapons**, click **Modify** on a missile, bomb, rocket or torpedo ([Weapons](Weapons)).
2. The editor, **Modify: (weapon)**, opens. Give it a **Name** (by default `<weapon> (custom)`).
3. Change values in the **Simple** tab, the **Advanced** tab, or both.
4. **Save**: it goes into My weapons (**Open My weapons** in the message takes you there). With nothing changed, it
   says so and saves nothing. **Cancel** leaves without saving.

### Simple

![The weapon editor, Simple tab: an AIM-9M after Absurd, each value next to the game's](images/my-weapons-editor.png)

Each value sits next to the game's own (*Game: …*), with its own quick buttons (**×2**, **×5**, **×10**; **5**, **30**,
**1600** kt for the nuclear charge) and a button that puts it back as in the game. A changed value is outlined. Only the
values the weapon has are shown:

- **Explosive** (kg). The blast radius grows as the cube root; the explosion shown in game follows the charge.
- **Nuclear charge** (kt): makes it a nuclear weapon, like the game's nuclear bombs (5 kt to 1.6 Mt); 0 = none. For bombs,
  missiles and rockets.
- **Motor thrust** (kN): faster, and farther with a longer burn.
- **Burn time** (s).
- **Top speed** (Mach).
- **Max G**: how tight it can turn. Guided missiles only; WTFTD raises the autopilot's limit and the fins with it, as the
  turn needs all three.
- **Range** (km).
- **Weight** (kg): heavier is slower and shorter-ranged.

**Quick settings** set them all at once:

- **All ×2** and **All ×10**: every value doubled or ×10, the nuclear charge and the weight aside;
- **Absurd**: explosive ×100, thrust ×5, burn time ×2, at least Mach 6 and 100 G, range ×3;
- **Nuclear 20 kt** (where a nuclear charge fits): a 20 kt charge;
- **As in the game**: everything back.

### Advanced

![The weapon editor, Advanced tab: the values found for "angle", the lock angle changed](images/my-weapons-editor-advanced.png)

**Advanced (n values)** lists every value of the weapon's file in the game, block by block (*Missile / rocket ›
Guidance › IR / optical seeker*): guidance, seeker, autopilot, fuse, damage, penetration… The number beside the tab is
how many you changed.

- **Search a value (e.g. fuse, seeker, G)…** looks in the values' names, their descriptions and their blocks.
- **Changed only** shows only what you changed.
- Each value shows its description (hover for all of it), the game's value, and a field: a number, a switch for yes /
  no, or text (a list of numbers separated by commas). A field that can't be read turns red and isn't kept.
- The button at the end of a changed row puts it back.

A value changed here wins over the Simple tab. A value with no description yet says so on hover: change one thing at a
time and test it in game.

## Use it

Vehicle panel → **Loadout** → turn on the custom loadout → click a pylon of the *Custom* row → **My weapons**
([Loadouts and pylons](Loadouts-and-pylons)). It works on AI aircraft too, through their **Configure** in the
[Scenario editor](Scenario-editor).

A weapon you **Edit** later flies as it is now on every pylon that holds it: create the mission again. In game it keeps
the weapon's own name.

## Weapons of your vehicle packages

The weapons a [vehicle package](Mods#vehicles-of-their-own-mods) brought (the J-50's PL-15 and PL-10, the F-22 free
flight's missiles and guns, the CL-1201's bomb) are listed under **From your vehicle packages**, one title per
package: their category, guidance and mass, **View in 3D** (their own model), and **Modify**, which makes your own
version of one as of a game weapon (not of a gun or a launcher). The pylon picker offers them to any aircraft in a group
of their own. Their containers and bays (the J-50's), and the tanks' and ships' weapons, stay out. Removing the package
takes them away: WTFTD leaves the pylons that carried them empty.

No picture here: the screenshots' copy of WTFTD has no vehicle package installed.

## How it works underneath

My weapons are kept in `user/weapons.json`. WTFTD writes a new file per weapon under
`content/pkg_user/gameData/Weapons/wtftd/…`, which `include`s the game's own and overrides your values (a package's
weapon: the package's file). It never changes the game's file, so only your custom vehicles use it. Each pylon fires one
weapon at a time, as the game's presets do. A nuclear charge uses the game's own nuclear values (yield, blast falling off
with the square of the distance, the nuclear explosion effect).

## What's checked in game

Checked on an F-14B: 100 G turns, thrust ×5, 500 kg and 10 t of explosive, a nuclear AIM-9M and Mk 84, one weapon per
press, real names in the HUD.

## Limits

- The blast radius of ordinary explosive grows as the cube root of the charge: ×115 explosive ≈ ×5 radius. For a wide
  area, use a nuclear charge.
- A torpedo can't take a nuclear charge.
- A weapon carried in a launcher of its own (pods, multiple racks) can't be modified yet, nor ground-launched missiles on
  the vehicles that carry them (on a pylon, they can).
- The Advanced values are the game's own and not all of them have been tried in game: change one thing at a time and test
  it. A full test of a weapon made from the page (Simple + one Advanced value, on two pylons and an AI aircraft) is still
  on the [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md).


**Where:** Weapons → **My weapons**, and **Modify** on a row of the Weapons tab.

Your own versions of the game's missiles, bombs, rockets and torpedoes: more explosive, more thrust, more G, a nuclear
charge… on your pylons and on AI aircraft. Single-player missions only, with [custom vehicles](Custom-vehicles).

| My weapons: an AIM-9L at 100 G and thrust ×5, a nuclear AIM-9M, a 10-tonne Mk 82 | The weapon editor: Simple |
|---|---|
| ![My weapons](https://raw.githubusercontent.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/main/docs/screenshots/14-my-weapons.png) | ![Weapon editor](https://raw.githubusercontent.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/main/docs/screenshots/15-weapon-editor.png) |

![The weapon editor: Advanced](https://raw.githubusercontent.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/main/docs/screenshots/16-weapon-editor-advanced.png)

## Make a weapon

1. In **Weapons**, click **Modify** on a missile, bomb, rocket or torpedo.
2. Give it a **Name** (by default `<weapon> (custom)`).
3. **Simple** tab: **Explosive**, **Nuclear charge** (kilotons, like the game's nuclear bombs - it works on missiles
   too; 0 = none), **Motor thrust**, **Burn time**, **Top speed**, **Max G**, **Range**, **Weight**, each next to the game's
   value (*Game: …*). **Quick settings**: *All ×2*, *All ×10*, *Absurd*, *Nuclear 20 kt*, *As in the game*. The explosion
   shown follows the new charge.
4. **Advanced** tab: every value of the weapon's file - guidance, seeker, autopilot, fuse, damage, penetration… - block by
   block, searchable (**Search a value**, **Changed only**), each explained on hover. A value changed here wins over the
   Simple tab.
5. Save: it goes into My weapons.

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
version of one as of a game weapon. The pylon picker offers them to any aircraft in a group of their own. Their
containers and bays (the J-50's), and the tanks' and ships' weapons, stay out. Removing the package takes them away:
WTFTD leaves the pylons that carried them empty.

## How it works underneath

WTFTD writes a new file per weapon under `content/pkg_user/gameData/Weapons/wtftd/…`, which `include`s the game's own and
overrides your values (a package's weapon: the package's file). It never changes the game's file, so only your custom
vehicles use it. Each pylon fires one weapon
at a time, as the game's presets do. A nuclear charge uses the game's own nuclear values (yield, blast falling off with the
square of the distance, the nuclear explosion effect).

## What's checked in game

Checked on an F-14B: 100 G turns, thrust ×5, 500 kg and 10 t of explosive, a nuclear AIM-9M and Mk 84, one weapon per
press, real names in the HUD.

## Limits

- The blast radius of ordinary explosive grows as the cube root of the charge: ×115 explosive ≈ ×5 radius. For a wide
  area, use a nuclear charge.
- A weapon carried in a launcher of its own (pods, multiple racks) can't be modified yet, nor ground-launched missiles on
  the vehicles that carry them (on a pylon, they can).
- The Advanced values are the game's own and not all of them have been tried in game: change one thing at a time and test
  it. A full test of a weapon made from the page (Simple + one Advanced value, on two pylons and an AI aircraft) is still
  on the [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md).

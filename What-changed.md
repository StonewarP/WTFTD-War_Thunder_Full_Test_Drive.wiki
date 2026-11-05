
**Where:** Vehicles → **What changed**, and the update banner's **See what changed (n)**.

A real comparison between two game versions. The official patch notes list the key changes; this page shows everything
that moved in the numbers.

## What it shows

One patch at a time (**Game version**), newest first, one tab per group, each with how many vehicles, weapons or maps
it concerns:

- **New vehicles** and **Removed vehicles**;
- **Battle ratings**: one row per vehicle with AB, RB and SB side by side, before, after and by how much (`11.0 → 11.3
  +0.3`, up in orange, down in blue). A mode that didn't move shows its BR greyed, a new rank shows under the name, and
  the tab says how many vehicles went up and down (▲ / ▼);
- **Performance**, **Costs** (research, purchase, repair, rewards), **Ammunition**, **Loadouts and weapons** (with sensors,
  avionics, abilities);
- **Missiles, bombs, rockets, torpedoes**: the Weapons tab's columns, the IRCCM type, and every other value of the
  weapon's file: drag (`dragCx`, `CxK`), seeker field of view, fuse delay and arming distance, thrust, burn time and mass
  after burn of each stage, and the rest of its numbers and switches. The best known have a name; the others show where
  they are in the file (`gateWidth · guidance › opticalSeeker`), and hovering one shows its full path;
- **Maps and scenarios**.

One row per vehicle, weapon or shell, its changes listed together: **before → after**, in colour (*Better* / *Worse*)
only where better is really known.

## How to use it

- Pick a group by its tab: the tab you picked is kept for next time. The tabs and the table's headers stay at the top
  while you scroll.
- Filter by name (**Vehicle, weapon or map**), nation, vehicle type, game mode (*Values of this game mode*), and *My
  favorites, saved and owned vehicles*.
- A vehicle opens its panel, a weapon its row in the Weapons tab, a map its map.
- The sub-tab counts what you haven't seen, and a vehicle's panel says when it changed in the latest patch.

## How it works underneath

Each time the game data is rebuilt for a new game version, WTFTD compares the old database with the new one on your PC and
keeps the result, because old versions can't be rebuilt later. For the weapons it also keeps every value of their files
in `data/weapon_values.json` (about 3 MB; how they look and sound left out), to compare them at the next patch. The last 30 patches are kept in `user/patches.json`, so a
rebuild or removing the cache leaves them; Uninstall's *Your settings and library* removes them.

## Limits

- It starts with the **next** game update after you install WTFTD: nothing can be compared before (*Nothing to compare
  yet*).
- The weapons' file values (drag, seeker, fuses, thrust...) are kept from WTFTD 0.25.3 on: the first patch they show for
  is the one after your data was rebuilt with it.
- Going back to an older version after changing the data source is marked as such (*went back*), not shown as a patch.
- When WTFTD itself was updated between two versions, a value it now reads differently can show too; the page says so.
- Checked on real data built one version after the other; a live game update is still on the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md).

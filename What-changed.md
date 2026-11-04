# What changed

**Where:** Vehicles → **What changed**, and the update banner's **See what changed (n)**.

A real comparison between two game versions. The official patch notes list the key changes; this page shows everything
that moved in the numbers.

## What it shows

One patch at a time (**Game version**), newest first, with counts on top, then:

- **New vehicles** and **Removed vehicles**;
- **Battle ratings** (AB, RB, SB);
- **Performance**, **Costs** (research, purchase, repair, rewards), **Ammunition**, **Loadouts and weapons** (with sensors,
  avionics, abilities);
- **Missiles, bombs, rockets, torpedoes** (the items of the Weapons tab);
- **Maps and scenarios**.

Each row gives the value **Before** and **After**, in colour (*Better* / *Worse*) only where better is really known.

## How to use it

- Filter by name (**Vehicle, weapon or map**), nation, vehicle type, game mode (*Values of this game mode*), and *My
  favorites, saved and owned vehicles*.
- A vehicle opens its panel, a weapon its row in the Weapons tab, a map its map.
- The sub-tab counts what you haven't seen, and a vehicle's panel says when it changed in the latest patch.

## How it works underneath

Each time the game data is rebuilt for a new game version, WTFTD compares the old database with the new one on your PC and
keeps the result, because old versions can't be rebuilt later. The last 30 patches are kept in `user/patches.json`, so a
rebuild or removing the cache leaves them; Uninstall's *Your settings and library* removes them.

## Limits

- It starts with the **next** game update after you install WTFTD: nothing can be compared before (*Nothing to compare
  yet*).
- Going back to an older version after changing the data source is marked as such (*went back*), not shown as a patch.
- When WTFTD itself was updated between two versions, a value it now reads differently can show too; the page says so.
- Checked on real data built one version after the other; a live game update is still on the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md).

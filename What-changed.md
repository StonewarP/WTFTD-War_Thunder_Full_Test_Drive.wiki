**Where:** Vehicles → **What changed**, and the update banner's **See what changed (n)**.

A real comparison between two game versions. The official patch notes list the key changes; this page shows everything
that moved in the numbers.

The page fills in at the **next** game update after you install WTFTD: until then it says *Nothing to compare yet*,
and only offers to compare your game with the datamine ([below](#your-game-beside-the-datamine-and-the-dev-server)).

![What changed before the first game update: Nothing to compare yet](images/what-changed-empty.png)

## What it shows

One patch at a time (**Game version**), newest first, one tab per group, each with how many vehicles, weapons or maps
it concerns:

- **New vehicles** and **Removed vehicles**;
- **Battle ratings**: one row per vehicle with AB, RB and SB side by side, before, after and by how much (`11.0 → 11.3
  +0.3`, up in orange, down in blue). A mode that didn't move shows its BR greyed, a new rank shows under the name, and
  the tab says how many vehicles went up and down (▲ / ▼);
- **Performance**, **Costs** (research, purchase, repair, rewards), **Ammunition** (a shell's row names the vehicles
  that carry it), **Loadouts and weapons** (with sensors, avionics, abilities);
- **Missiles, bombs, rockets, torpedoes**: the Weapons tab's columns, the IRCCM type, and every other value of the
  weapon's file: drag (`dragCx`, `CxK`), seeker field of view, fuse delay and arming distance, thrust, burn time and mass
  after burn of each stage, and the rest of its numbers and switches. The best known have a name; the others show where
  they are in the file (`gateWidth · guidance › opticalSeeker`), and hovering one shows its full path;
- **Maps and scenarios**;
- **All game files**: every value that moved in the game files WTFTD reads (vehicles, flight models, weapons, maps,
  missions, economy, translations), from the next game update on. One row per file, its values under the file's own
  names (`Mass › MaxFuelMass0  5620 → 7570`); a file that is a vehicle's links to it. A new or removed file is one line, a
  language table gives its texts by id (the English one, or a translation that moved alone), any other text file its
  lines. This tab is where a change the other tabs don't compare shows: 2.61.0.24's automatic flap limits on the Su-27
  family (`flapsLimByIas`), a cockpit light, an unlock. A major update gives some 80,000 values in about 3,000 files.

![The battle ratings of the 2.59.0.100 → 2.61.0.9 update](images/what-changed-battle-ratings.png)

One row per vehicle, weapon or shell, its changes listed together: **before → after**, in colour (*Better* in blue /
*Worse* in orange) only where better is really known.

| Performance | Missiles, bombs, rockets, torpedoes |
|---|---|
| ![Performance changes, better in blue, worse in orange](images/what-changed-performance.png) | ![Weapon file values before and after](images/what-changed-weapons.png) |

## How to use it

The bar above the tabs:

- **Game version**: the patch to show, as *from → to · date*. An entry is marked *went back* when the data went back to
  an older version, *dev client* when it was built from a dev server client, *no change compared* when the update moved
  nothing the page compares.
- **Vehicle, weapon or map**: filters by name.
- **All nations** and **All vehicle types**: one nation, one vehicle type (Ground, Aircraft, Helicopters, Boats, Ships).
- **All** / **AB** / **RB** / **SB** (*Values of this game mode*): with a mode picked, the values that have one per game
  mode (battle ratings, repair costs, Silver Lions rewards) show that mode's only.
- **My favorites, saved and owned vehicles**: only the vehicles you starred, saved in My vehicles or marked as owned
  ([My hangar](My-hangar)).
- **Copy for Reddit** and **Copy for Discord**: see [Share it](#share-it).

Then:

- Pick a group by its tab: the tab you picked is kept for next time. The tabs and the table's headers stay at the top
  while you scroll. A long list shows 200 rows at a time: **Show n more** adds the next ones.
- A vehicle opens its panel, a weapon its row in the Weapons tab, a map its map.
- The sub-tab counts what you haven't seen, and a vehicle's panel says when it changed in the latest patch
  (*Changed in* version: *n* value(s)); that line opens this page filtered to the vehicle.

## Share it

**Copy for Reddit** and **Copy for Discord** (in the bar, after the filters) put what's on show on the clipboard as
text to paste in a post or a message: the patch's versions, then each group with its count, a line per vehicle, weapon or
map with its values before → after (battle ratings mode by mode). New and removed vehicles come as one line of names; when
two vehicles share a name, their nation follows it. The filters apply: filter by nation, type or *My favorites...* first
to share only that. The text ends with a link to WTFTD.

It's Markdown lists, not tables: Discord shows no tables. A Discord message holds 2000 characters, so *Copy for Discord*
keeps the first lines that fit and says how many are left out; Reddit's holds the whole of most patches.

## Your game beside the datamine, and the dev server

WTFTD can keep two databases: your installed game's and the community datamine's. With your game as the data source,
**Compare with the datamine** (at the top of the page) downloads the datamine (about 1 GB the first time, Git as for the
datamine source) and builds its newest version apart, in a few minutes, its progress on the page; with the datamine as
the source, **Read my game too** reads your game's files apart. The pair then shows in **Game version**, always your game
on the left, with the same tabs. **Update** follows its source when it moves, **Remove** frees the space.

With both kept, the **Data** button at the top switches between them at once (see [Settings](Settings)).

The datamine follows the newest version there is, and nothing in it says dev or live:

- a whole version ahead of your game (2.60 against 2.59): it's the dev server's, while one is open. The entry is *Dev server
  2.60.0.33 ↔ your game 2.59.0.98*;
- a patch ahead (2.59.0.99 against 2.59.0.98): a live patch you haven't installed yet, *Datamine … ↔ your game …*;
- behind: no dev server is open, or the datamine hasn't caught up yet; the page says so.

The dev client itself installs with its own launcher in a folder of its own, not in your game's.

If the game WTFTD reads is a dev server client (its folder has Gaijin's `matchingdevmode` file, or `curCircuit "dev"` in its
`config.blk`, read only), the **Data** button says *your game · dev server*, a patch built from it is marked *dev client*,
and the page doesn't offer to download what your game already is. Going back to the live game afterwards is marked
*went back*.

## How it works underneath

Each time the game data is rebuilt for a new game version, WTFTD compares the old database with the new one on your PC and
keeps the result, because old versions can't be rebuilt later. Just before, while it unpacks the new game files beside
the old ones, it compares them file by file for **All game files**; with the datamine as the source, it copies aside the
files the datamine's update replaces and compares those. Each patch's file changes are kept in `user/patches/<versions>.json`
(a few MB for a major update), loaded only when the patch is opened. For the weapons it also keeps every value of their files
in `data/weapon_values.json` (about 3 MB; how they look and sound left out), to compare them at the next patch. The last 30 patches are kept in `user/patches.json`, so a
rebuild or removing the cache leaves them; Uninstall's *Your settings and library* removes them.

The dev server's data is built by WTFTD in a process of its own, into `.cache/dev`: your game data, its files and the patch
history are never touched by it, and its comparison isn't kept in the history.

## Limits

- It starts with the **next** game update after you install WTFTD: nothing can be compared before (*Nothing to compare
  yet*).
- The weapons' file values (drag, seeker, fuses, thrust...) are kept from WTFTD 0.25.3 on: the first patch they show for
  is the one after your data was rebuilt with it.
- Going back to an older version after changing the data source is marked as such (*went back*), not shown as a patch.
- An update that moved nothing the other tabs compare is listed all the same, marked *no change compared*: what it changed
  shows in **All game files**.
- **All game files** covers the files WTFTD unpacks (vehicles, weapons, sensors, damage models, maps, missions, economy
  and unlocks, translations), not the interface's scripts, sounds, models or textures. A fix in the game's code or made on
  Gaijin's servers changes no file, so a line of the official notes can have nothing here. The values keep the files' own
  names, untranslated. *Copy for Reddit / Discord* leaves this tab out.
- When WTFTD itself was updated between two versions, a value it now reads differently can show too; the page says so.
- Checked on real data built one version after the other; a live game update is still on the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md).

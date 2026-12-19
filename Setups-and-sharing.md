**Where:** the vehicle panel (Save, Share), Vehicles → **My vehicles**, Maps → **My maps**, **My missions**, and the
**Import** button of those tabs.

Your library keeps what you set up, and anything in it can be sent to a friend as a short code or a `.wtftd` file.

## Your library

| Tab | What it holds | How to add to it |
|---|---|---|
| **My vehicles** | Saved vehicle setups: loadout, ammo, modifications, cheats and fuel. | The save button (**Save to My vehicles**) at the bottom of the vehicle panel, then give it a name. |
| **My maps** | Saved map variants from the [Scenario editor](Scenario-editor), with the map's settings. | Maps → a map → **Save...** |
| **My weapons** | Your own versions of the game's weapons. | Weapons → **Modify** ([My weapons](My-weapons)). |
| **My missions** | Saved vehicle + map pairs, and the mission files created in the game. | The save button of the bottom bar ([My missions](My-missions)). |

Each tab shows how many it holds. Shares you import land in the same tabs.

### My vehicles

![My vehicles with six saved setups](images/setups-and-sharing-my-vehicles.png)

Each row has the vehicle's picture, flag, the name you gave and the date, then:

- **Choose** puts the setup in the bottom bar without opening it (a tick shows the one already in the bar);
- **Open** opens it in the vehicle panel, to look at it or change it, and puts it in the bar too;
- **Share** (the share icon) opens the Share window ([below](#share-and-import));
- the bin deletes it, at once.

The vehicle filters of the Vehicles tab (category, nations, rank, BR, type, stats, options) also filter My vehicles: the
tab counts every saved vehicle, and a line under the list gives how many the filters hide. A saved vehicle can also
become an AI unit in the [Scenario editor](Scenario-editor), its loadout included.

### My maps

![My maps with three saved variants](images/setups-and-sharing-my-maps.png)

Each row has the map's picture, the variant's name, its map and kind, and how many editor changes it holds. **Choose**
makes it the mission's map in the bottom bar; **Open** chooses it and opens its map window in Maps, to edit it again.
Share and the bin work as in My vehicles. A map imported from a game mission is marked *imported* and can't be shared.

A setup belongs to the vehicle, not to the map: **Save to My vehicles** keeps the vehicle's own setup for any map. The
map's settings (enemies, time, weather) and editor changes belong to the map variant.

## Share and import

1. Click **Share**: the share icon of the vehicle panel, or of a row of My vehicles, My maps, My missions (saved or
   created), My weapons (or its **Share all**) or Challenges.
2. The **Share** window says what it holds (*Vehicle*, *Map*, *Mission*, *Weapon* or *Challenge*, and its name). **Copy code**
   copies a short code to send, **Save as file** saves a `.wtftd` file in your Downloads folder.
3. Your friend clicks **Import** in WTFTD (My vehicles, My maps or My missions) and pastes the code, then **Import**; or
   **Open a file...**; or drops the `.wtftd` file on the window.
4. It lands in the right tab, which opens: My vehicles, My maps, My missions, My weapons or Challenges. A message says
   *Imported:* with its name and where to find it. They check it, then **Create mission**.

| Share | Import |
|---|---|
| ![The Share window of a vehicle](images/share.png) | ![The Import window with a code pasted](images/setups-and-sharing-import.png) |

![The message after an import](images/setups-and-sharing-imported.png)

A share holds the same thing you have: vehicle, loadout, ammo, map, editor changes, cheats. A shared mission comes
without its file name, so it never replaces a mission of yours: it gets its own. User missions are single-player, so
each of you plays it on your own PC.

Share codes are also what a bug report needs: the **Feedback** button adds the open vehicle's setup code for you.

## Import a game mission

**Import** also takes a War Thunder user mission, as players share them: its `.zip` (or its `.blk`), with **Open a
file...** or dropped on the window. WTFTD reads and checks each mission in it, runs nothing of it, and gives three entries:

- in **My missions**, the mission as its creator made it: its map, its vehicle, its settings;
- in **My maps**, its map, marked *imported*: its targets, zones, rules and texts, to play with any other vehicle (only
  the player's vehicle changes);
- in **My vehicles**, the vehicle its creator gave the player, with its preset and ammo, to take onto any other map.

A vehicle you don't own drives through [custom vehicles](Custom-vehicles). The mission's texts (`.csv`) go into the
game with it. Its map opens in the map editor like the others: its targets can be moved, removed or added to, then
saved as a variant of your own. On the Mods tab, a dropped `.zip` goes to [Mods](Mods) instead.

Good to know:

- Imported again, a mission replaces its entries; another mission under the same file name is kept apart.
- A mission without a player vehicle of its own (a PvE mission where each player brings their own) gets a start of
  WTFTD's: in the first zone named for a spawn, else beside the first unit of the player's side. Only its map comes in,
  in My maps (*{name} has no player vehicle of its own: pick yours, then Create mission.*); the map editor moves the
  start. Not checked in game yet.
- When the mission gives unlimited ammo, its vehicle in My vehicles gets the game's normal load (a mission may set
  only a few shells, refilled by its own rules).
- A mission on a map the game doesn't have (a terrain of its own, shipped beside it) is refused: WTFTD can't
  install a terrain.
- What a mission imports of your UserMissions folder (a template, as the T-14's test drive imports
  `UserMissions/template/testflight_template.blk`) is kept with it, from the archive or from the game, and goes into the
  game beside each mission made of it (`UserMissions/<mission>.imports/`, deleted with that mission). So the mission
  still loads once that file is gone from UserMissions. A mission imported before WTFTD kept these, whose file is gone,
  is refused with the file's name: import it again, or install its vehicle package again. Templates in an archive
  (files without a player of their own) are not imported as missions.
- An imported map or mission can't be shared: a friend's WTFTD hasn't got the mission. Send them its `.zip`.
- Once none of its entries is left in My maps or My missions, the copy WTFTD kept goes too.
- An archive must stay under about 1.5 MB.

## How it works underneath

Saved setups, map variants and missions are JSON files in your `user` folder (for example `user/setups.json` for My
vehicles, `user/variants.json` for My maps), inside `%LOCALAPPDATA%\WTFTD`. A share code is the same data, compressed
into text (it starts with `WTFTD1.`); a `.wtftd` file is that data as plain JSON. On import, every value is checked as
what it should be (side, count, route speed, BR, pylon counts...) and the page only runs the app's own scripts.

## Limits

- An imported vehicle or map must exist in your game data: *This vehicle isn't in your game data* means your data is
  older (or newer) than your friend's - update it in [Settings](Settings). A text that isn't a share gives *This is not
  a WTFTD code.*
- Missions created with a very old WTFTD may have no saved setup to share.
- Only import shares from people you trust, and keep WTFTD up to date: version 0.22.1 fixed a problem where a shared
  map or mission could run a script in the app.

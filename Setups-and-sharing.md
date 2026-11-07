
**Where:** the vehicle panel (Save, Share), Vehicles → **My vehicles**, Maps → **My maps**, **My missions**, and the
**Import** button of those tabs.

Your library keeps what you set up, and anything in it can be sent to a friend as a short code or a `.wtftd` file.

## Your library

| Tab | What it holds | How to add to it |
|---|---|---|
| **My vehicles** | Saved vehicle setups: loadout, ammo, modifications, cheats, start and fuel. | The save button (**Save to My vehicles**) at the bottom of the vehicle panel, then give it a name. |
| **My maps** | Saved map variants from the [Scenario editor](Scenario-editor), with the map's settings. | Maps → a map → **Save…** |
| **My weapons** | Your own versions of the game's weapons. | Weapons → **Modify** ([My weapons](My-weapons)). |
| **My missions** | Saved vehicle + map pairs, and the mission files created in the game. | The save button of the bottom bar ([My missions](My-missions)). |

In **My vehicles**, **Choose** puts a setup in the bottom bar without opening it; **Open** opens it in the vehicle panel. My maps has the same two buttons.
The vehicle filters of the Vehicles tab also filter My vehicles: the tab counts every saved vehicle, and a line under
the list gives how many the filters hide. A saved vehicle can also become an AI unit in the
[Scenario editor](Scenario-editor), its loadout included.

A setup belongs to the vehicle, not to the map: **Save to My vehicles** keeps the vehicle's own setup for any map. The
map's settings (enemies, time, weather) and editor changes belong to the map variant.

## Share and import

1. Click **Share** (vehicle panel, or a row of My vehicles, My maps, My missions or Challenges).
2. **Copy code** to send a short code, or **Save as file** to save a `.wtftd` file in your Downloads folder.
3. Your friend clicks **Import** in WTFTD and pastes the code, or **Open a file…**, or drops the `.wtftd` file on the window.
4. It lands in the right tab: My vehicles, My maps, My missions or Challenges. They check it, then **Create mission**.

A share holds the same thing you have: vehicle, loadout, ammo, map, editor changes, cheats. User missions are
single-player, so each of you plays it on your own PC.

Share codes are also what a bug report needs: the **Feedback** button adds your setup's code for you.

![The Share window of a vehicle](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/share.png)

## How it works underneath

Saved setups, map variants and missions are JSON files in your `user` folder (for example `user/variants.json` for My
maps), inside `%LOCALAPPDATA%\WTFTD`. A share code is the same data, compressed into text. On import, every value is
checked as what it should be (side, count, route speed, BR, pylon counts…) and the page only runs the app's own scripts.

## Limits

- An imported vehicle or map must exist in your game data: *This vehicle isn't in your game data* means your data is
  older (or newer) than your friend's - update it in [Settings](Settings).
- Missions created with a very old WTFTD may have no saved setup to share.
- Only import shares from people you trust, and keep WTFTD up to date: version 0.22.1 fixed a problem where a shared
  map or mission could run a script in the app.

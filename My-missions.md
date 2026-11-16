
**Where:** My missions → **My missions**. The menu's counter shows how many you have (saved and created).

Your vehicle + map pairs, ready to create again, and the mission files WTFTD created in the game.

![My missions: saved missions and the missions created in the game](images/my-missions.png)

## What's in it

At the top: **Import** takes a friend's shared mission or a War Thunder user mission
([Setups and sharing](Setups-and-sharing#share-and-import)); **Open UserMissions** shows the game's folder.

**Saved missions**: vehicle + map pairs you saved with the save button of the bottom bar (*Save this mission (vehicle +
map)*), or imported. Each row shows the vehicle, the name you gave, the vehicle + the map (or your saved variant) and the
date. A saved mission keeps the vehicle's setup, the map variant with its editor changes and settings, and the mission's
options (type, difficulty, title, description).

- **Choose** puts the pair back in the bottom bar, to change it first.
- **Create mission** writes it straight away.
- **Share** sends it ([Setups and sharing](Setups-and-sharing)). One imported from a game mission can't be shared: send
  its `.zip` instead.
- The bin deletes it.

**Created in the game**: the mission files WTFTD wrote in your `UserMissions` folder, newest first, with their file name
and date.

- **Load** opens the mission's vehicle in its panel, with the setup the mission was created with.
- **Share** sends that setup as a saved mission.
- The bin deletes the file and its texts.
- The test missions of the [vehicle packages](Mods#vehicles-of-their-own-mods) you installed are listed too, with their
  title as the game shows it and their package: the bin takes that one mission out of the game, the vehicle stays
  (deleting the package takes all of them).

To delete several, tick them (or **All**) and click **Delete ({n})**, then **Click again to confirm**:

![Two missions ticked: Delete asks for a second click](images/my-missions-delete.png)

## How to use it

1. Pick a vehicle and a map (see [Your first mission](Your-first-mission)).
2. Click the save button of the bottom bar and give the mission a name.
3. Later, open My missions and **Create mission** (or **Choose** to change it first).

## How it works underneath

Saved pairs are kept in `user/combos.json` with the vehicle's setup and the map variant. Created missions are the `.blk`
files WTFTD wrote into `War Thunder/UserMissions/` (named `wtftd_<vehicle>.blk` unless you named them in the
**Mission** window); the game lists them under **Single missions → User missions** by their title. The setup each one was
created with is kept in `user/missions/`. Uninstall's *Missions created by WTFTD* part removes those files and keeps the
other missions of the folder.

## Limits

- Missions created with an old WTFTD may have no saved setup: **Share** then says *This mission has no saved setup (made
  with an older WTFTD).*, and **Load** opens the vehicle with a fresh setup.
- [Challenges](Challenges) have their own sub-tab in this menu; their missions are listed here too
  (`wtftd_ch-<challenge>-<difficulty>-<vehicle>.blk`).

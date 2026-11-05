
**Where:** My missions → **My missions**. The menu's counter shows how many you have.

Your vehicle + map pairs, ready to create again, and the mission files WTFTD created in the game.

![My missions: saved missions and the missions created in the game](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/my-missions.png)

## What's in it

- **Saved missions**: vehicle + map pairs you saved with the save button of the bottom bar (*Save this mission (vehicle +
  map)*), or imported from a friend's share. **Choose** puts the pair back in the bottom bar, to change it first;
  **Create mission** writes it straight away; **Share** sends it ([Setups and sharing](Setups-and-sharing)); the bin deletes it.
- **Created in the game**: the mission files in your `UserMissions` folder. **Load** opens a mission's vehicle and setup
  again; **Share** sends it; the bin deletes the file. **Open UserMissions** shows the folder.

## How to use it

1. Pick a vehicle and a map (see [Your first mission](Your-first-mission)).
2. Click the save button of the bottom bar and give the mission a name.
3. Later, open My missions and **Create mission** (or **Choose** to change it first).

## How it works underneath

Saved pairs are kept in your `user` folder with the vehicle's setup and the map variant. Created missions are the `.blk`
files WTFTD wrote into `War Thunder/UserMissions/`; the game lists them under **Single missions → User missions** by their
title. Uninstall's *Missions created by WTFTD* part removes those files and keeps the other missions of the folder.

## Limits

- Missions created with an old WTFTD may have no saved setup: *This mission has no saved setup*.
- [Challenges](Challenges) have their own sub-tab in this menu.

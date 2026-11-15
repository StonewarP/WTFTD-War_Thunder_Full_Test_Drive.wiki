
**Where:** Maps → **Maps** and Maps → **My maps**.

Every map you can test on, each with the game's own tactical map as its picture. A mission is a vehicle and a map:
pick them in any order.

![Maps and scenarios](https://raw.githubusercontent.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/main/docs/screenshots/13-maps.png)

## What's in the Maps tab

- **Test drive maps**: 100+ official Test Drive / Test Flight scenarios with their targets - firing range, Fulda, naval
  range, airfields, heli ranges, carriers, seaplane bases… - plus the **hangar maps** (regular, winter, Halloween, Lunar
  New Year, anniversary).
- **All the game's other maps** (beta): the game's 131 other maps as a **bare map** - you alone, no targets - for each
  kind of vehicle the map suits, placed where the game's own missions (battles, training…) put that kind of vehicle.
  Aircraft start in the air. Add units with **Edit on the map**.
- **Ground battle maps** (beta): the game's Domination layouts, see [Ground battle maps](Ground-battle-maps).

**For {your vehicle}** shows the maps that suit the vehicle you picked first; **All** shows every one. **Search a map…**
filters by name. Tags tell a map's kind (jet, carrier, seaplane, helicopter, drone, night, hangar…).

## Choosing a map

1. Click a map: a window lists its **variants** (scenarios), with their kind of start (*Ground start*, *Air start*) and
   whose targets they hold.
2. **Choose** a variant: it goes into the bottom bar.
3. Or **Edit on the map** to change it in the [Scenario editor](Scenario-editor) (move, add or remove units, your start),
   even before picking a vehicle.

If the map you picked doesn't suit the vehicle you take next, WTFTD says so and picks another one.

## Map settings

Once a variant is chosen, the map window shows **Settings of {map}**. They belong to the map: they go with any vehicle,
and into the variant when you save it.

- **Enemy units**: *As in the scenario*, *Don't shoot back* or *Shoot*.
- **Time of day**: as scenario, day, morning, noon, evening, dusk, dawn, night.
- **Weather**: as scenario, clear, good, hazy, thin clouds, cloudy, cloudy & windy, overcast, poor, rain, thunderstorm, fog.

Where and how you start (ground or air, altitude, speed, heading) is set on the map itself: **Edit on the map → You**.

## My maps

An edited variant can be **saved** under a name (**Save…**), then chosen again with any vehicle, edited, **Update**d,
**Rename**d or deleted (with Undo). Saved variants live in **My maps**, where **Choose** makes one the mission's map and
**Open** opens it. They can be [shared](Setups-and-sharing#share-and-import).

**Import** also takes a War Thunder user mission, as players share them (a `.zip`, or its `.blk`): see
[Import a game mission](Setups-and-sharing#import-a-game-mission).

## How it works underneath

The scenarios and their maps come from the game database WTFTD built from the game files. The tactical map pictures are
read from the game's texture packs (`content/base/res/*.dxp.bin`), which are Oodle-compressed: WTFTD uses the official
Oodle runtime (`oo2core_<n>_win64.dll` on Windows, `liboo2core*.dylib` on macOS, `liboo2corelinux64.so.<n>` on Linux,
version 6+) that many other games ship
(Battlefield, Call of Duty, Cyberpunk…). It finds one in your Steam / Epic / game folders, or you set it in
[Settings](Settings). Without one, a scenario's map is captured from the game's local page (`localhost:8111`) the first
time you play it with WTFTD open. Maps show as a small copy, each decoded once.

Saved variants are kept in `user/variants.json`.

## Limits

- *Map not installed*: the game doesn't have that level's files on this PC.
- On macOS and Linux few games ship an Oodle runtime (the Windows games run by Proton carry the Windows one, which Linux
  can't load), so map backgrounds usually come from the capture described above.
- Bare maps are beta. Ground, air and naval starts were checked in game.
- A few scenarios pick their spawn or enemies from your vehicle's nation (Mozdok heli / UCAV, Denmark hydrobase): the
  editor shows their default branch.

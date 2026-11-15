
**Where:** the cube button of a vehicle (**View in 3D**), **View in 3D** on a weapon in the Weapons tab or on a skin, and
the **2D / 3D** switch of the [Scenario editor](Scenario-editor). **Prototype.**

See a vehicle's or a weapon's model with its textures and paint, and a level as a 3D map - read from your own game files.

## Vehicles and weapons

- **Drag** to turn, **wheel** to zoom.
- A weapon has its **Position** - *Stowed*, *Deployed* or *In its container* when the game has them - and its **Parts**
  (body, engine / booster, fins, caps), which can be left out one by one.
- A vehicle can show one of your skins, and a mod's vehicle shows too, from its own packs ([Mods](Mods)).
- The model shows at once, and its textures join it (*Textures n/total*).

![The 3D view of the F-14B](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/3d-view.png)

## The real map in 3D

In the scenario editor, the 2D / 3D switch shows the relief of the whole level, air maps included, the ground in its real
colours, water, buildings, bridges, walls, trees with their leaves, your units as their real models, assets, and the zones
as volumes. Add, select, move and turn units as on the flat map; **right drag** turns the view, the **wheel** zooms. The
relief and the ground take a few seconds, the objects of a big level about a minute, and you can work meanwhile.

## How it works underneath

The 3D views read your own game on your PC: models from its `.grp` packs, textures from its `.dxp.bin` packs, materials
from `dynModelDesc.bin` and `riDesc.bin` (a mod's model carries its own), levels from `levels/<map>.bin`, assets from `aces.vromfs.bin`. The local server
only finds them; the page decodes them with its own decoder (`web/lzdecode.js`, a port of an MIT-licensed decoder) instead
of the Oodle runtime. The app lists the game's models and textures in the background when it starts, so the first view has
nothing to wait for.

**Nothing of the game's files is stored, nothing can be exported, and no model or texture is in this project.** They
aren't endorsed by Gaijin. The one thing kept is a picture of each mod's vehicle and skin, drawn once for the lists, in
WTFTD's cache on your PC.

## Limits

- They need the game on this PC, whichever data source you chose, and Python 3.14+ (the packaged apps have it).
- The paint is an approximation: the game's shaders are private.
- Tracks and wheels stay at rest, and weapons don't show on pylons.
- On the map, the ground stays soft up close (the game's detail layers and grass aren't drawn), and some levels' colours
  look mottled without them.
- About 40 of the 500 assets have nothing to show on the 3D map and keep their marker; an asset's trees have no leaves; a
  very large asset may slow the view.
- A skin of a ground vehicle and a `.dds` skin in the 3D view are not checked yet.

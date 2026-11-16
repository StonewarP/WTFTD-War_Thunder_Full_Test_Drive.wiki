**Where:** the cube button of a vehicle's panel (**View in 3D**), **View in 3D** on a weapon in the Weapons tab and in
My weapons, on a skin (the vehicle panel's skins, Mods → Skins), and the **2D / 3D** switch of the
[Scenario editor](Scenario-editor). **Prototype.**

See a vehicle's or a weapon's model with its textures and paint, and a level as a 3D map - read from your own game files.

## Vehicles and weapons

The window has the name at the top left and, at the top right, what it's doing: *Reading the model from your game...*,
then the model's size (*n triangles*). The model shows at once and its textures join it, counted meanwhile
(*Textures n/total*). A model the app can't read
says *This model can't be read from your game files.*

- The model turns slowly on its own until you touch it. **Drag** to turn, **wheel** to zoom (the hint at the bottom
  says so).
- A vehicle can show one of your skins (from its panel or Mods → Skins): the top line then says *skin:* and its name,
  or that the skin can't be drawn here and the normal paint shows. A mod's vehicle shows too, from its own packs
  ([Mods](Mods)).

![The 3D view of the F-14B](images/3d-view.png)

A weapon has two more controls under the model, when the game has what they need:

- **Position**: *Stowed*, *Deployed* or *In its container*, when the game has a model for each (fins folded or open,
  a missile in its tube...). The view keeps its angle when you switch.
- **Parts**: the weapon's parts (*Body*, *Engine* / booster, *Fins*, *Caps*...), each a button: click one to leave it
  out, again to bring it back.

| Position | Parts |
|---|---|
| ![The Spike ER deployed, its Position switch](images/3d-views-weapon-position.png) | ![The Matra Super 530F, its Parts buttons](images/3d-views-weapon-parts.png) |

## The real map in 3D

In the scenario editor, the **2D / 3D** switch shows the relief of the whole level, air maps included, the ground in its
real colours, water, buildings, bridges, walls, trees with their leaves, your units as their real models, assets, and the
zones as volumes. Add, select, move and turn units as on the flat map; **right drag** turns the view, the **wheel**
zooms. The relief and the ground take a few seconds, the objects of a big level about a minute (*Objects n/total* shows
meanwhile), and you can work meanwhile.

![The Fulda Gap test drive in 3D in the scenario editor](images/3d-views-map.png)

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

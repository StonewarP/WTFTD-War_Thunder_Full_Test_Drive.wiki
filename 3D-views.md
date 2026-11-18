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

## Radars and warners

A vehicle with a radar, a radar warning receiver or a missile warner shows what they cover round its model, and a bar
under it lists them, a line each: what it is (radar, search or tracking radar, IRST, passive receiver (ESM), radar
warning receiver, missile warning), then its name and range, its colours, and a radar's scan zones.

- **The name** is a button: click it to show or hide what it covers. The first radar and the warners show at once.
- A radar draws two volumes from the aircraft's nose (from the middle of a tank or a ship): pale blue, how far its
  antenna turns (*Antenna travel*); green, the zone one of its search modes sweeps (*Scan zone*), picked from the
  buttons at the end of its line by its size (*120° × 6°*: width by height; a radar with one shows it as text). The
  widest shows first.
- A missile warner draws its sensors in orange round the vehicle: the Rafale's SPECTRA has two of 180° that see all
  round, the F-111A's AN/AAR-32 one of 140° × 90° that only watches behind.
- A radar warning receiver draws its sectors in violet, a little wider than the missile warner's: two halves for most
  western ones, ten slices plus the top and the bottom for the MiG-29's SPO-15.
- *Ranges not to scale*: a radar's 60 km would hide a 15 m aircraft, so the volumes all have one length. Only the angles
  are the game's.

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
of the Oodle runtime. What a radar or a warner covers comes from the game's sensor files
(`gamedata/sensors`), read with the rest of the data: each search mode's width and bars, the antenna's limits, each
warner's sectors. The app lists the game's models and textures in the background when it starts, so the first view has
nothing to wait for.

**Nothing of the game's files is stored, nothing can be exported, and no model or texture is in this project.** They
aren't endorsed by Gaijin. The one thing kept is a picture of each mod's vehicle and skin, drawn once for the lists, in
WTFTD's cache on your PC.

## Limits

- They need the game on this PC, whichever data source you chose, and Python 3.14+ (the packaged apps have it).
- The paint is an approximation: the game's shaders are private.
- Tracks and wheels stay at rest, and weapons don't show on pylons.
- A radar's volumes start at the aircraft's nose, or a ground vehicle's middle, not at the radar itself: an Apache's
  mast radar shows at its nose. A radar and an IRST in one file share one antenna travel.
- On the map, the ground stays soft up close (the game's detail layers and grass aren't drawn), and some levels' colours
  look mottled without them.
- About 40 of the 500 assets have nothing to show on the 3D map and keep their marker; an asset's trees have no leaves; a
  very large asset may slow the view.
- A skin of a ground vehicle and a `.dds` skin in the 3D view are not checked yet.

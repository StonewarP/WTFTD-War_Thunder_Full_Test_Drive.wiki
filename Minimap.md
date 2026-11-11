
**Where:** In flight → My overlay → **Minimap**. **Windows and Linux. Off until you turn it on.**

The game's own map in the overlay: bigger than the game's and zoomable around you, with your aircraft, its trail, what
never moves (airfields, capture zones, bases) and the distance and heading to your nearest airfield. Allies only if you
ask. **Never an enemy.**

![The minimap's sample](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/minimap-sample.png)

*The minimap's sample drawn by WTFTD's own code over a tactical map: your aircraft and its trail (yellow), an allied aircraft (blue), the airfields, a zone and the way to the nearest airfield. In flight the picture is the game's own map, Windows draws it, and each mark has a dark edge.*

## Turn it on

1. Turn on My overlay ([My overlay and alarms](My-overlay-and-alarms)).
2. In the Minimap tab, **Show it**: *In flight* (or *Never*).
3. Drag it on the picture of your screen, and resize it by the grip in its corner (or set *Left*, *Top* and *Size* in px).

## Settings

| Setting | Choices |
|---|---|
| **Zoom** | *Whole map*, ×2, ×4, ×8 (around you) |
| **Shape** | *Square* or *Round* |
| **Up** | *North* or *Your nose* |
| **Your trail** | On or off |
| **Allied aircraft** | Off by default |
| **Allied AI units (ground and sea)** | Off by default |
| **Opacity, %** | The minimap's own |
| **Map darker, %** | 0 to 80 % (30 % by default), so the marks stand out |
| **Size of the marks** | *Your aircraft*, *Allies*, *Airfields*, *Zones and bases*: each 50 to 400 % of the usual size |

Airfields show as runways, drawn at least a tenth of the minimap long, with `AF … km …°` leading to your nearest one. Each
mark has a dark edge.

![The Minimap tab of My overlay](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/my-overlay-minimap-tab.png)

## How it works underneath

WTFTD reads the game's local map data on your PC - `/map_info.json`, `/map_obj.json` and `/map.img` on `127.0.0.1:8111` -
4 times a second. It keeps your aircraft and the objects that never move (airfields, capture zones, bombing and
defending points), and, only if you turned them on, allied aircraft and allied AI units. Your aircraft glides smoothly
between readings. Windows draws the minimap with GDI+, Linux with cairo: it turns the map and reads it as the game sends
it, JPEG (on Linux through gdk-pixbuf) or PNG.

**The game's map data also lists the enemies it has spotted: WTFTD drops them as soon as it reads them.** Gaijin's staff
consider enemy markers on an overlay built from this data to be an ESP overlay; WTFTD never shows them. See
[Safety and fair play](Safety-and-fair-play).

## Limits

- Allies are told apart by their colour only, as the game shows them: blue, or a squadmate's green. The game doesn't say
  a unit's team, nor who's an AI; in an air battle the vehicles and ships are the AI. With a colour-blind palette in the
  game, check that they still read as allies, or leave them off.
- Nose up, the map runs off its edge near the sides of the map.
- The names of the kinds of objects kept were never checked in a battle: if a kind is missing, the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md)
  says how to report it.
- **Barely flown yet, and not in Simulator battles**: if the minimap showed your position where the game's own map doesn't,
  turn it off there.
- Windows and Linux, hidden on macOS; on Linux as [My overlay](My-overlay-and-alarms#limits): X11 or XWayland and a
  compositor, not flown over the game yet.

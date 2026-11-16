
**Where:** In flight → My overlay → **Minimap**. **Windows and Linux. Off until you turn it on.**

The game's own map in the overlay: bigger than the game's and zoomable around you, with your aircraft, its trail, what
never moves (airfields, capture zones, bases) and the distance and heading to your nearest airfield. Allies only if you
ask. **Never an enemy.**

![The minimap's sample](images/minimap-sample.png)

*The minimap's sample drawn by WTFTD's own code over a tactical map: your aircraft and its trail (yellow), an allied aircraft (blue), the airfields, a zone and the way to the nearest airfield. In flight the picture is the game's own map, Windows draws it, and each mark has a dark edge.*

## Turn it on

1. Turn on My overlay ([My overlay and alarms](My-overlay-and-alarms)).
2. In the Minimap tab, **Show it**: *In flight* (or *Never*, the default).
3. Drag it on the picture of your screen at the top of My overlay, and resize it by the grip in its corner (or set
   **Left, px**, **Top, px** and **Size, px**).

![The Minimap tab of My overlay: what it shows, how it looks, the size of the marks and where it goes](images/my-overlay-minimap-tab.png)

## Settings

**Minimap**

- **Show it**: *Never* or *In flight*.
- **Zoom**: *Whole map*, or *×2*, *×4*, *×8* around you.
- **Opacity, %**: the minimap's own (85 % by default), apart from the text's.
- **Map darker, %**: darkens the game's map picture, 0 to 80 % (30 % by default), so the marks stand out.
- **Shape**: *Square* or *Round*.
- **Up**: *North*, or *Your nose* (the map turns with your heading).
- **Your trail**: the way you flew, on by default.
- **Allied aircraft**: off by default.
- **Allied AI units (ground and sea)**: off by default.

**Size of the marks**: **Your aircraft, %**, **Allies, %**, **Airfields, %** and **Zones and bases, %**, each 50 to
400 % of the usual size.

**Where**: **Left, px** and **Top, px** (its top left corner on the screen, 40 and 1100 by default) and **Size, px**
(80 to 3000, 560 by default).

Airfields show as runways, drawn at least a tenth of the minimap long, with `AF … km …°` leading to your nearest one. Each
mark has a dark edge.

## How it works underneath

WTFTD reads the game's local map data on your PC - `/map_info.json` and `/map_obj.json` on `127.0.0.1:8111`, 10 times a
second, and the map's picture `/map.img` once per map. It keeps your aircraft and the objects that never move
(airfields, capture zones, bombing and defending points), and, only if you turned them on, allied aircraft and allied AI
units. Your aircraft glides smoothly between readings. Windows draws the minimap with GDI+, Linux with cairo: it turns
the map and reads it as the game sends it, JPEG (on Linux through gdk-pixbuf) or PNG.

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


**Where:** In flight → My overlay → **HUD**. **Windows and Linux. Off until you turn it on.**

A fighter's head-up display over the game, drawn from your own aircraft's numbers: heading, a pitch ladder that turns
with the bank, the flight path marker, speed and altitude, vertical speed, G, Mach, angle of attack, throttle and fuel.
Inspired by real HUDs, not a copy of one.

| American / NATO | Russian | Chinese |
|---|---|---|
| ![HUD, American / NATO style](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/hud-nato.png) | ![HUD, Russian style](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/hud-russian.png) | ![HUD, Chinese style](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/hud-chinese.png) |

*The three styles drawn by WTFTD's own code with the app's sample values, over a plain sky: not a game screenshot.*

## Turn it on

1. Turn on My overlay (**Turn on the overlay and alarms**, see [My overlay and alarms](My-overlay-and-alarms)).
2. In the HUD tab, **Show it**: *On jets and helicopters*, *Always* or *Never*.

## Settings

| Setting | Choices |
|---|---|
| **Style** | *By nation*, *American / NATO* (knots and feet, scrolling scales), *Russian* (km/h and metres in the corners, a moving horizon, angle of attack and G scales), *Chinese*. By nation, every nation other than these gets the NATO style; any aircraft can have another one through its own overlay. |
| **Units** | *The style's*, *km/h and metres*, *Knots and feet* |
| **HUD language** | *The style's* (English, Russian or Chinese), or English, Russian, Chinese |
| **Colour** | Any |
| **Where** | Two places, **Cockpit view** and **Outside view**, each with *Across*, *Down* and *Size, %* |
| **Key: cockpit / outside** | Switches the HUD between its two places: the game doesn't say which view you're in |
| **What it shows** | Heading, Pitch ladder, Flight path marker, Speed, Altitude, Throttle and fuel |

A speed alarm lights the HUD's speed.

The **Cockpit window** of [Flight data](Flight-data) has a **HUD** button that fills it with the same HUD, for a second
screen.

![The HUD tab of My overlay](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/my-overlay-hud-tab.png)

## How it works underneath

The HUD is drawn in the overlay's own window from the game's local data on `127.0.0.1:8111` (`/state` and
`/indicators`). It reads the game about 40 times a second and draws between readings, so the scales scroll smoothly.
Where the game sends no pitch or bank (aircraft without an artificial horizon, such as the J-16), they're worked out from
the climb, the angle of attack, the roll rate and the turn: within a degree most of the time on a recorded F-15A flight.

It uses your own aircraft only: no target, no threat, no other aircraft.

## Limits

- It isn't lined up with the game's horizon or its sights. The overlay can't know where the game's camera looks or how far
  it zooms, so the pitch ladder and the flight path marker are drawn at a fixed scale around the middle of the HUD. Its
  size brings them closer.
- Worked-out pitch and bank (J-16…) can lag a fast roll by a moment.
- There's no G alarm: the game gives no G limit per aircraft.
- **Barely flown yet**: the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md)
  lists what to check (signs of bank and pitch, the Russian and Chinese styles, frame rate).
- Windows and Linux, hidden on macOS; on Linux as [My overlay](My-overlay-and-alarms#limits): X11 or XWayland and a
  compositor, not flown over the game yet.

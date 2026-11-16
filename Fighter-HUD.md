
**Where:** In flight → My overlay → **HUD**. **Windows and Linux. Off until you turn it on.**

A fighter's head-up display over the game, drawn from your own aircraft's numbers: heading, a pitch ladder that turns
with the bank, the flight path marker, speed and altitude, vertical speed, G, Mach, angle of attack, throttle and fuel.
Inspired by real HUDs, not a copy of one.

| American / NATO | Russian | Chinese |
|---|---|---|
| ![HUD, American / NATO style](images/hud-nato.png) | ![HUD, Russian style](images/hud-russian.png) | ![HUD, Chinese style](images/hud-chinese.png) |

*The three styles drawn by WTFTD's own code with the app's sample values, over a plain sky: not a game screenshot.*

## Turn it on

1. Turn on My overlay (**Turn on the overlay and alarms**, see [My overlay and alarms](My-overlay-and-alarms)).
2. In the HUD tab, **Show it**: *Never* (the default), *On jets and helicopters* or *Always*.
3. Place it: the picture of your screen at the top of My overlay shows it with sample values, where it will be in flight.

![The HUD tab of My overlay: Fighter HUD, Where and What it shows](images/my-overlay-hud-tab.png)

![The HUD with sample values on the picture of your screen, at the cockpit view's place](images/fighter-hud-preview.png)

## Settings

**Fighter HUD**

- **Show it**: *Never*, *On jets and helicopters*, or *Always* (propeller aircraft too).
- **Style**: *By nation*, *American / NATO* (knots and feet, scrolling scales), *Russian* (km/h and metres in the
  corners, a moving horizon, angle of attack and G scales) or *Chinese*. By nation, Soviet and Russian aircraft get the
  Russian style, Chinese ones the Chinese style, every other nation the NATO style; any aircraft can have another one
  through its own overlay (**Overlay for**).
- **Units**: *The style's* (knots and feet for the NATO style, km/h and metres for the others), *km/h and metres* or
  *Knots and feet*.
- **HUD language**: *The style's* (English, Russian or Chinese words), or *English*, *Russian*, *Chinese*.
- **Colour**: the HUD's colour, green by default. An alarm on the airframe, the gear or the flaps lights the HUD's speed
  in the alert colour.

**Where**: the HUD has two places, **Cockpit view** and **Outside view**, each with its own:

- **Across** and **Down**: how far the HUD's centre sits from the middle of the screen, in pixels (0 and 0: in the
  middle).
- **Size, %**: its size, in % of the screen's height (60 % in the cockpit view, 100 % outside by default).
- **Key: cockpit / outside**: switches the HUD between its two places, since the game doesn't say which view you're in.
  Click the field, then press a key, a mouse button or a joystick button; Esc removes it.

**What it shows**: **Heading**, **Pitch ladder**, **Flight path marker**, **Speed**, **Altitude**, **Throttle and
fuel**, each on or off (all on by default).

The **Cockpit window** of [Flight data](Flight-data) has a **HUD** button that fills it with the same HUD, for a second
screen.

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
- Only the speed lights up with an alarm (airframe, gear, flaps): a G load or angle of attack alarm of My overlay
  doesn't light the HUD's G or AoA.
- **Barely flown yet**: the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md)
  lists what to check (signs of bank and pitch, the Russian and Chinese styles, frame rate).
- Windows and Linux, hidden on macOS; on Linux as [My overlay](My-overlay-and-alarms#limits): X11 or XWayland and a
  compositor, not flown over the game yet.


**Where:** In flight → **My overlay**. **Windows only. Off until you turn it on.**

While you play, a small click-through window over the game shows the lines you write - speed against the limit,
altitude, fuel, any value the game sends - and WTFTD beeps before your aircraft breaks. It works in aircraft and
helicopters, and has overlays of its own for tanks and ships. The same window carries the [Fighter HUD](Fighter-HUD) and
the [Minimap](Minimap).

![My overlay: the picture of your screen with the lines placed on it, and the overlay itself](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/my-overlay.png)

## Turn it on

1. In flight → My overlay → **Turn on the overlay and alarms**.
2. Optionally **Show it on my screen now (sample values)** to see it over your desktop.
3. Fly. It shows in flight, hides in the hangar and when the game isn't in front. Changes apply at once.

By default it shows your speed against each limit (`IAS 1284 / 1540 km/h`), Mach, and gear and flaps when they are out.

## The preview

The top of the page is your screen, to scale, with an outline of the game's HUD on a 16:9 screen. **Use a screenshot of
the game** (or paste one with Ctrl+V) to place things on your real HUD. Drag a text block or the minimap where you want
it, and resize it by the grip in its corner. Sample values show here; in flight you get the real ones.

## The tabs

### Lines

Write what you like. Values go between braces: click one to add it to the line you're editing. `{mach:3}` sets the
decimals, and any field the game sends works under its own name, like `{RPM 2}`. The values are grouped:

- **Vehicle**: *Vehicle name* (what you're in, in your language; a custom vehicle shows its real vehicle's name).
- **Speed**: IAS, TAS, Mach, max speed, max Mach, *km/h left*, airframe %, swept wing note.
- **Gear, flaps, airbrake**: gear %, gear max speed, gear limit %, flaps %, flaps max speed, flaps limit %, airbrake %.
- **Flight**: altitude, climb rate, AoA, AoS, G, max G, roll rate, heading, pitch, bank, horizontal speed, acceleration,
  specific excess power, turn time, turn rate, turn radius.
- **Engine and fuel**: throttle, RPM, thrust, power, oil temp, fuel, fuel capacity, fuel %, total thrust, thrust/weight,
  mass (no weapons), fuel use, fuel time left, range left.
- **My stats**: kills per death, win rate, battles, kills, deaths (from [My battles](My-battles)), and kills, deaths and
  kills per death of the battle under way.

Each line has: **Shows** (*Always*, *Gear down*, *Flaps out*, *Airbrake out*, *During an alarm*, *While recording*),
**Alert colour with** (which alarm turns it to the alert colour), **Size**, **Colour**, its alarms, and **Options**:
*Flash with its alarm*, *Hide when a value is N/A* and **Show only if** a condition.

Its alarms show under each line:

- A line that turns red with **Airframe**, **Gear** or **Flaps** shows that alarm's thresholds: **Red from** and **Beeps
  from** (% of the limit), *Beeps closer up to the break* and its **Gap at the threshold**. They are the alarm's own, the
  same as in the Alarms tab: a change in one place shows in the other.
- **Add an alarm**, up to four per line, each different: its **Alert if** condition on any value (`fuel % < 15`, `G > 9`,
  `AoA > 20`; conditions combine with **AND** / **OR**), its pitch, length or sound file and **Test**, **Red from** (the
  value the line turns red from, before the beep; empty: with the beep) and **Continuous at** (the value where its beeps
  have come closer and closer from the **Gap at the threshold** to one continuous sound; empty: they repeat as set in
  Sounds). A line's alarm turns it to the alert colour, beeps and lights the glow; **Remove** deletes it.

![The Lines tab: each line, when it shows, its alert, size and colour](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/my-overlay-lines-tab.png)

### Blocks

Up to four **text blocks** at different places of the screen, each at its own size, with **Columns**, a **Frame** and a
**Background** (its colour and opacity, truly see-through).

![The Text blocks tab](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/my-overlay-blocks-tab.png)

### Look

**Font**, **Text size**, **Opacity**, **Bold**, **Italic**, **Line spacing**, an **Outline** in the colour you choose (or,
without one, a soft dark halo so light text reads on a light sky), and **Colours** for the text, the alert, and - for the
whole overlay or a line - names, values and units. **Limits shown as** *Speeds*, *Percentages* or *Both*.

![The Look tab: font, size, colours, outline, opacity](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/my-overlay-look-tab.png)

### HUD and Minimap

See [Fighter HUD](Fighter-HUD) and [Minimap](Minimap).

### Alarms

- **Airframe**, **Gear** and **Flaps**: each on or off, **Red from** and **Beeps from** (% of limit; 93 %, 90 %, 90 % by
  default for both: set *Red from* lower and the line turns red before it beeps; an example shows the speeds they mean),
  **Pitch (Hz)**, **Length (ms)** and **Test**.
- *Beeps closer up to the break* (on by default): at *Beeps from* the beeps are apart by the **Gap at the threshold**
  (700 ms), then closer and closer as the speed nears the limit, one continuous sound at 100 %. Off, they repeat every
  **Repeat every (ms)** (Sounds).
- **Sound**: the beep, or **Choose a file…** (mp3, wav, ogg and what else your browser reads, kept as a short .wav, 15 s at
  most) for each alarm and alert.
- **Sounds**: **Volume**, **Repeat every (ms)**, **Sound output** (Windows default or another), *Beep only when the game is in front*, *No beeps
  with the engines stopped*.
- **Glow around the screen during an alarm**: a soft glow, its **colour** (the alert colour until you pick one), **size**
  (% of the screen), and **Make the glow flash** with its cycle. Clicks go through it and it never takes the focus.
- *Gear and flaps % even when retracted* (the alarms still only follow them out).

![The Alarms tab: airframe, gear and flaps alarms, sounds and the glow](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/my-overlay-alarms-tab.png)

### Behaviour

- **Show the window in flight** (off: beeps only).
- **Hide the overlay after a crash** (the beeps always stop).
- **Hide the overlay while the aircraft is unknown**.
- **Keys**: **Show / hide key**, **Key to hold to hide the overlay**, **Key to mute the alarms**, **Record key** (starts
  and stops a [Flight data](Flight-data) recording; `REC` shows while it records). Click the field, then press a key; Esc removes it. Keys work with the game in front.
- **Timing**: *Read the game every* and *Curves and logs every* (ms).

![The Behaviour tab: display, keys and timing](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/my-overlay-behaviour-tab.png)

## Overlays per aircraft or type

**Overlay for** picks which overlay you edit. An aircraft's own overlay comes first, then its type's (*All fighters*,
*All attackers*, *All bombers*, *All helicopters*), then *All jets* / *All propeller aircraft*, then *All aircraft*. Tanks
and ships have *All ground vehicles* and *All ships*. **New overlay for an aircraft or a type** starts as a copy of what you
see; **Delete this overlay** removes it. The right one loads by itself when the aircraft is recognised (*Flying …: using
“…”*). **Back to default** resets the overlay (with Undo).

## How it works underneath

WTFTD reads the game's local page on your PC, `127.0.0.1:8111` - `/state` (speeds, engines, fuel…) and `/indicators`
(instruments) - several times a second, and draws a separate, click-through window over the game. Nothing is injected
into the game, and nothing touches it.

To know the limits, it must know the aircraft: first from the mission WTFTD generated, then from the game's `/indicators`,
and, when that one is blank, from the aircraft's fuel capacity, engines and the model the game saved in `global.blk`
(read only). In doubt the overlay says `AIRCRAFT UNKNOWN`, stays silent, and never guesses. The limits come from the
flight model in the game data ([Breaking limits](Vehicles-and-research-trees#breaking-limits)).

**Crash detection**: when the aircraft hits the ground or water, every engine's RPM and throttle drop to 0 from one reading
to the next: the alarms stop at once (and the overlay hides, if you asked). Landings, belly landings and 11 G pulls don't
trigger it. An aircraft breaking up in the air keeps its engines running: there the battle log tells, by your player name,
learnt from your replays ([My battles](My-battles)), so another player's crash never silences your alarms.

Your stats in a line count only the battle log lines that name you.

## Limits

- Windows only.
- Mostly flown on jets in test flights: helicopters, propeller aircraft, real battles and other game languages are less
  tested. Tanks and ships aren't checked in game yet. See the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md).
- Variable-sweep wings show the swept-back limit: the game doesn't send the wing position.
- Thrust/weight reads a little high when loaded: the game doesn't tell the weapons' mass.
- Fuel use is an average over a short time; turn time assumes a level turn.
- With **Unbreakable airframe**, the overlay says so and doesn't beep.
- An engine shot out, then gliding to the ground: no engine left to fall to 0, so no crash detection.

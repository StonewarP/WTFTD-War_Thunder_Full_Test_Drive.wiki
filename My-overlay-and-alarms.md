
**Where:** In flight → **My overlay**. **Windows and Linux. Off until you turn it on.**

While you play, a small click-through window over the game shows the lines you write - speed against the limit,
altitude, fuel, any value the game sends - and WTFTD beeps before your aircraft breaks. It works in aircraft and
helicopters, and has overlays of its own for tanks and ships. The same window carries the [Fighter HUD](Fighter-HUD) and
the [Minimap](Minimap).

![My overlay: the picture of your screen with the lines placed on it, and the overlay itself](images/my-overlay.png)

## Turn it on

1. In flight → My overlay → **Turn on the overlay and alarms**.
2. Optionally **Show it on my screen now (sample values)** to see it over your desktop.
3. Fly. It shows in flight, hides in the hangar and when the game isn't in front. Changes apply at once.

By default it shows your speed against each limit (`IAS 1284 / 1540 km/h`), Mach, and gear and flaps when they are out.

## The preview

The top of the page is your screen, to scale, with an outline of the game's HUD on a 16:9 screen. **Use a screenshot of
the game** (or paste one with Ctrl+V) to place things on your real HUD. Drag a text block or the minimap where you want
it, and resize it by the grip in its corner. Sample values show here; in flight you get the real ones.
**Remove the screenshot** goes back to the outline; the screenshot is kept in this browser only. Next to the picture of
your screen, the zoom shows the same lines big enough to read, in the overlay's font and colours. The HUD and the minimap
show on the picture too, with sample values, once their **Show it** is on.

## The tabs

### Lines

Write what you like. Values go between braces: type `{` in a line, or click its **{ } Value** button, and a list of
every value opens under the line, each with its `{name}` and unit. What you type after the brace (or in the button's
search field) narrows it down by the start of a word, in your language or in the `{name}`: `{te` lists the
temperatures. ↑↓ and Enter add the value where you were typing, Esc closes the list, and a value's US unit buttons
(`ft`, `kt`, `mph`, `°F`...) add it in that unit, `{alt:ft}`. `{mach:3}` sets the
decimals, `{turn_pct:bar}` draws a % as a gauge of ten blocks (`██████░░░░`, full from 100 %; `{turn_pct:bar20/5}`: 20 blocks of 5 % each), and any field the game sends works under its own name, like `{RPM 2}`.

![The list of values opened by a line's { } Value button: a search field, each value's {name}, unit and US units](images/my-overlay-values.png)

**US units**, value by value: `{alt:ft}`, `{ias:kt}` or `{ias:mph}`, `{vy:fpm}` (ft/min), `{accel:fts2}` (ft/s²),
`{fuel:lb}`, `{thrust:lbf}`, `{oil:f}` (°F), `{range:nm}` or `{range:mi}`; with decimals too, `{alt:ft:1}`. The unit you
write after the value is yours to type (`{ias:kt} kt`), so a line can mix them; a value that can't be in that unit says
N/A. Alarms, Flight data and the logs stay in metric.

**Several engines**: throttle, RPM, thrust, power, oil and water temperature, manifold pressure, mixture, radiator,
propeller pitch and efficiency show every engine, `2700 / 2650`, one engine as before. An alarm on one of them goes off as
soon as one engine passes its threshold. Flight data and the logs keep engine 1 (and the total thrust); `{RPM 2}` still
reads that engine alone.

The values are grouped:

- **Vehicle**: *Vehicle name* (what you're in, in your language; a custom vehicle shows its real vehicle's name).
- **Speed**: IAS, TAS, Mach, max speed, max Mach, *km/h left*, airframe %, swept wing note, specific energy (J/kg:
  height and speed together), excess power (W) and drag (kgf), worked out from the thrust, the mass and the acceleration.
- **Gear, flaps, airbrake**: gear %, gear max speed, gear limit %, flaps %, flaps max speed, flaps limit %, airbrake %,
  wing sweep % and its lever % (variable-sweep wings).
- **Flight**: altitude, radar altitude (above the ground), climb rate, glide range (to sea level at the slope you're
  descending), AoA, critical AoA (and negative), AoA % of critical, AoS, G, max G, G limit (and negative), G load % of
  limit, roll rate, full roll time, heading, pitch, bank, horizontal speed, acceleration, specific excess power, turn
  time, reference turn time (the game's card: the aircraft's best turn, with WEP while a throttle is past 100 %; given
  for most aircraft), turn % of the reference, turn rate (deg/s and rad/s), turn radius, aileron, elevator and rudder %.
- **Engine and fuel**: throttle, RPM, RPM % of critical (the RPM that damages the engine, from the flight model; the
  engine nearest it), thrust, nozzle angle (deg, 0 aft, 90 down: Harrier), power, manifold pressure, mixture, propeller pitch (deg and the lever's %), propeller
  efficiency, supercharger stage, oil temp and how fast it moves (°C/s, over 10 s), water temp and how fast it moves,
  cylinder head temp and how fast it moves (from the cockpit's gauge: an F4U has one, a Fw 190 A not), radiator, oil radiator, fuel, fuel
  capacity, fuel %, total thrust, thrust/weight, mass (with a line's weapons carried), mass without fuel, fuel use, fuel
  per hp and per hour (BSFC, kg/hp/h) and per kgf of thrust (TSFC, kg/kgf/h), fuel time left, range left. What an
  aircraft doesn't have (water temp on a jet, mixture on most of them) says N/A.
- **My stats**: kills per death, win rate, battles, kills, deaths (from [My battles](My-battles)), and kills, deaths and
  kills per death of the battle under way.

Each line has: **Shows** (*Always*, *Gear down*, *Flaps out*, *Airbrake out*, *During an alarm*, *During its alarm*,
*While recording*), **Size**, **Colour**, **Show** (a line showing a value with a limit or a reference: speed, Mach,
gear, flaps, G, angle of attack, turn, fuel. *Value* against the limit, *640 / 700 km/h*; its *%*, *91 %*; a *Gauge*,
`█████████░`, its **Blocks** (1 to 40) and **Step** (% each block is worth; changing the blocks keeps it full at 100 %
until a step is set); or the value with one of them. It rewrites what follows the line's name), **Weapons, kg** (a line
showing the G limit, the G load, the mass, thrust/weight, excess power or drag: the weapons it counts in the aircraft's mass, which the game
doesn't send; its alarms and Try follow it, so one line per loadout, or an overlay per aircraft, each keeps its own), its
alarms, and **Options**: *Hide when a value is N/A*, its **Alignment** (left, or the block's right edge) and **Show
only if** a condition.

On the left of each line, **▲** and **▼** move it up or down; on the right, its bin deletes it. **Add a line** (under the
lines) adds an empty one to Block 1. A line's **Size** left empty takes the overlay's **Text size**, and the cross next
to its **Colour** (*Use the overlay's colour*) takes it back to the overlay's. With more than one text block, **Block**
says which one the line goes to. Its **Options** also hold its own **Values** and **Units** colours (a cross: *Same as
the text*). **Show only if** and an alarm's **Alert if** take up to four conditions, **Add a condition** adding one and
its cross removing it; they all join with the same **AND** or **OR**.

**Its alarms** show under it, up to six, each added from **Add an alarm**. Each one folds into a single line that
says what it does (*red 85 % · beep 93 % · continuous 100 %*), with **Test** (its sound), **Try**, **Edit** and its bin;
**Edit** opens it in three groups, **When it goes off**, **Sound** and **Look**:

- **Airframe**, **Gear**, **Flaps**, **G load** or **Angle of attack**: one of the aircraft's limits, in % of it.
  **Red from (%)** and **Beeps from (%)** (93 % for the airframe, 90 % for the others; *Red from* lower and the line turns red
  before it beeps, empty: with the beep). **Beeps closing in** (on by default): at *Beeps from* the beeps are
  apart by the **Gap (ms)** (700 by default), then closer and closer, one continuous sound from **Continuous (%)** of the
  limit, 100 % at first: a sound held without a gap (your sound file looped), until the value drops back.
- **On a value**: an **Alert if** condition on any value (`fuel % < 15`, `G > 9`, `AoA > 20`; conditions combine with
  **AND** / **OR**), **Red from** a value of its own, **Continuous at** the value where its beeps have come closer and
  closer from the gap to one continuous sound (empty: they repeat).

![An alarm on the airframe unfolded by Edit: When it goes off, Sound and Look, and the line's Options](images/my-overlay-alarm-edit.png)

![An alarm On a value: Alert if Fuel % < 15, Add a condition, Red from 20](images/my-overlay-value-alarm.png)

Each alarm also has its **Pitch (Hz)** and **Length (ms)**, or a sound file (**Choose a file…**: mp3, wav, ogg and what else your
browser reads, kept as a short .wav, 15 s at most), **Test**, its **Colour** (the overlay's alert colour until you pick
one; with several alarms on, the line takes the colour of the last one in its list: orange at the first threshold, red
at the next), **Flashes**, the parts that flash (name, value, unit), and their **Cycle (ms)** (empty: with its beeps, in the
alarm's colour from each beep for half the beat at least, so the flashes close in with them and stay steady when the
sound is continuous; an alarm that doesn't beep flashes every 500 ms; the glow flashes on the same clock). A flashing
part is never hidden: out of its turn it takes the line's own colour, so its value stays readable, **Repeat (ms)** (when its beeps don't close in; empty:
300 ms), **After (ms)** (it must last that long before it turns the line red and beeps), its **Glow**
around the screen (in its colour, **Glow size (%)** of the screen, **Glow flashes**; with several alarms on,
the last one's; clicks go through it and it never takes the focus), and **Remove**.
The same alarm on two lines (IAS and Mach both on the airframe) beeps once.
The **Sound** list holds *Beep* (its **Pitch (Hz)** and **Length (ms)**) and the files added with **Choose a file…**,
which every alarm can then pick.

**Try** (next to *Test*) checks an alarm without flying: a slider of the value it follows (its limit's %, or its value)
goes from quiet to past its break. Move it: the overlay shows on your screen as it would be at that value, the line's
speed, Mach number, G, angle of attack or fuel following it, red and flashing, its glow, and it beeps as in flight,
closing in, after its delay (a sound file of yours at its own length). Only that alarm reacts; the other lines
keep the sample values. In flight, the value moves in your flight, on your aircraft's own limits, the other lines
showing your flight; an alarm of the flight that comes on wins over the trial. **Stop** ends it, and so does leaving
the page; a trial left alone a minute stops by itself.

![The Lines tab: each line, its { } Value button, when it shows, size and colour; typing {te lists the temperatures under the line](images/my-overlay-lines-tab.png)

### Text blocks

Up to four **text blocks** at different places of the screen, each at its own size, with a **Title**, **Columns**, a
**Frame** and a **Background** (its colour and opacity, truly see-through). A block **Shows** its lines, or the last
lines (**Lines shown**) of **the game chat** or **the battle log**, as the game sends them.

Each block is a card: **Block 1** is the overlay's main text, **Add a block** adds another (up to four in all), and a
block's bin deletes it, its lines going back to Block 1. **X** and **Y** place the block's top left corner in screen
pixels (or drag it on the picture), **Size, %** scales it (10 to 400 %, or by the grip in its corner), **Columns** sets
1 to 4 columns, **Frame, px** (0 to 8) draws a frame in its **Frame colour**, and **Background** (a switch) fills it in
its **Background colour** at a **Background opacity** of 100, 75, 50 or 25 %. **Add a line** in a block's card adds a
line to that block.

**Align as a table** (off by default) lines a block's lines up in columns, in the overlay and in the preview: each line
is cut into its name (the text before its first value), each value and the text after it, and the n-th piece of every
line sits under the others. **Names** start (*Left*) or end (*Right*) at the same place, and so do **Values**; the text
between or after values (` / `, a unit) starts right after its column. The spaces that padded a name become one, the gap
before the values. A title, the chat, the battle log, a line without a value and a line without a name (`{vehicle}`
alone) are written as they are, out of the table; with **Columns** above 1, each column lines up on its own. A line out
of the table, or any line of a block without it, starts on the left, or ends on the block's right edge with
**Alignment: Right** in the line's options (the width of the table's columns doesn't change for it).

```
Names left, values right    Names right, values left

IAS   640 / 1540 km/h        IAS 640  / 1540 km/h
MACH 0.75 / 2.10            MACH 0.75 / 2.10
G     3.1                      G 3.1
```

![A block as a table, names left and values right, a {vehicle} line on its right edge: on the picture of your screen and in the zoom](images/my-overlay-table.png)

![The Text blocks tab: place, title, what it shows, size, columns, Align as a table with Names and Values, frame and background](images/my-overlay-blocks-tab.png)

### Look

**Font**, **Text size**, **Opacity**, **Bold**, **Italic**, **Line spacing**, an **Outline** in the colour you choose (or,
without one, a soft dark halo so light text reads on a light sky), and **Colours** for the text, the alert, and - for the
whole overlay or a line - names, values and units.

**Font** takes any font installed on your PC, typed or picked from the list (Consolas by default). **Text size (px)**
goes from 6 to 400 (40 by default), **Line spacing, px** from -50 to 200, **Outline, px** from 0 to 4, **Opacity (%)**
from 10 to 100. **Values** and **Units** follow the **Text** colour until you pick one; their cross takes them back to
it.

![The Look tab: font, size, colours, outline, opacity](images/my-overlay-look-tab.png)

### HUD and Minimap

See [Fighter HUD](Fighter-HUD) and [Minimap](Minimap).

![The HUD tab](images/my-overlay-hud-tab.png)

![The Minimap tab](images/my-overlay-minimap-tab.png)

### Sounds

- **Sounds**: **Volume**, **Sound output** (the system's default or another: Windows' outputs, or on Linux those PulseAudio or PipeWire lists), *Beep only when the game is in front*, *No beeps with the engines stopped*. The first **Sound output** reads *Windows default* on Windows, *System default* on Linux; **Volume, %** goes from 0 to 100.
- *Gear and flaps % even when retracted* (the alarms still only follow them out) - in the Behaviour tab.

An overlay saved before 0.27 moves over once: each line gets the alarm it turned red with, as it was set in the old
Alarms tab, every alarm the overlay's glow if it was on, its repeat if it wasn't 300 ms and its flash cycle if it
wasn't 500 ms, and G load and angle of attack get lines of their own, shown
during their alarm.

![The Sounds tab: sound output, volume, and when to beep](images/my-overlay-alarms-tab.png)

### Behaviour

- **Show the window in flight** (off: beeps only).
- **Keep the overlay once shot down or crashed** (off: it hides until the next spawn; the beeps always stop).
  In a battle the overlay shows from your spawn to your death, stopped on an airfield or paused included; leaving
  or switching your aircraft (modes with respawns) and the battle's end hide it too. Never while you choose a
  vehicle, before your spawn.
- **Hide the overlay while the aircraft is unknown**.
- **Keys**: **Show / hide key**, **Key to hold to hide the overlay**, **Key to mute the alarms**, **Record key** (starts
  and stops a [Flight data](Flight-data) recording; `REC` shows while it records), **Key to hold for the aircraft's
  sheet** (its speed limits, gear, flaps, G and AoA limits at this mass, WEP time, take-off rockets, mass, in place of
  the lines), **Key for the next overlay** (goes through your overlays, the one for all aircraft first, until the next
  spawn). Click the field, then press a key, a mouse button (middle or side; on Linux the middle one only) or a joystick
  button; Esc removes it. Keys work with the game in front.
- **Timing**: *Read the game every* and *Curves and logs every* (ms). **Read the game every, ms**: 50 to 1,000 (100 by default);
  **Curves and logs every, ms**: how often [Flight data](Flight-data)'s curves and logs keep a reading, 100 to 10,000
  (1,000 by default; five a second during a Test bench run).

![The Behaviour tab: display, keys and timing](images/my-overlay-behaviour-tab.png)

## Overlays per aircraft or type

**Overlay for** picks which overlay you edit. An aircraft's own overlay comes first, then its type's (*All fighters*,
*All attackers*, *All bombers*, *All helicopters*), then *All jets* / *All propeller aircraft*, then *All aircraft*. Tanks
and ships have *All ground vehicles* and *All ships*. **New overlay for an aircraft or a type** starts as a copy of what you
see; **Delete this overlay** removes it. The right one loads by itself when the aircraft is recognised (*Flying …: using
“…”*). **Back to default** resets the overlay (with Undo). Type an aircraft or a type in **New overlay for an aircraft or a type**
and click **Add** (*Pick an aircraft or a type from the list* if it isn't one of them).

## How it works underneath

WTFTD reads the game's local page on your PC, `127.0.0.1:8111` - `/state` (speeds, engines, fuel…) and `/indicators`
(instruments) - several times a second, and draws a separate, click-through window over the game. Nothing is injected
into the game, and nothing touches it. On Linux those windows are X11 windows drawn with cairo, see-through thanks to
the desktop's compositor; the sounds go through PulseAudio or PipeWire (else ALSA), the keys come from X and the
joystick buttons from `/dev/input/js*`.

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

- Windows and Linux, hidden on macOS. On Linux it needs X11 (XWayland on a Wayland session) and a compositor, and was
  only checked in a virtual machine, never over the game: on a Wayland session the desktop may keep a full-screen game
  above it (My overlay says so: play in a borderless window then). The keys work while an X window (the game's) has the
  keyboard.
- Mostly flown on jets in test flights: helicopters, propeller aircraft, real battles and other game languages are less
  tested. Tanks and ships aren't checked in game yet. See the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md).
- Variable-sweep wings: the airframe's limit follows the wings as the game sends their sweep, between the flight model's
  limits (MiG-23ML: 892 km/h wings forward, 1,312 at half sweep, 1,470 swept back); while the game doesn't send it, the
  swept-back limit shows, noted *(swept limit)*. Their G limit isn't shown: the flight model gives one per sweep.
- Thrust/weight reads a little high when loaded, and the G limit too, unless the line's **Weapons, kg** is set: the game
  doesn't tell the weapons' mass, nor what is left once some are fired or dropped. The G
  limit is the wings' load at the mass flown, as the flight model gives it; the angle of attack is the game's own,
  against the wing's critical angle: both are estimates, not checked in game yet.
- WEP left is counted from the spawn while a throttle is past 100 % (the game sends no such reading); take-off rockets
  show on the aircraft's sheet only, the game doesn't say when they burn.
- Gear and flaps past their breaking speed count as torn off, and their alarm stays quiet until the next spawn.
- Fuel use is an average over a short time, and so are BSFC and TSFC; turn time assumes a level turn. Drag and excess
  power follow the acceleration over 2 s, so they move about; they count the aircraft empty plus its fuel, plus the
  line's **Weapons, kg**. Glide range is at the slope of the moment, down to sea level, not the aircraft's best glide. The reference turn time is the game's card,
  a sustained turn at about 1,000 m: a hard turn bleeding speed can go past 100 %, and several modern jets share the same
  figure (18.8 s, 18.3 s with WEP).
- With **Unbreakable airframe**, the overlay says so and doesn't beep.
- An engine shot out, then gliding to the ground: no engine left to fall to 0, so no crash detection.

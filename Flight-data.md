
**Where:** In flight → **Flight data**. **Windows and Linux.**

What the game reports while you fly, as live curves; a recorder that writes CSV logs for Excel; a flight report, an export
for Tacview, and a cockpit window for a second screen. It works in aircraft and helicopters, and in tanks and ships.

## Live curves

Fly with this tab open: the curves start by themselves. Pick the values under the chart - speed, altitude, G, turn time,
fuel use… the same values as [My overlay](My-overlay-and-alarms#lines). Each value gets its own strip on a shared time
axis, with the value under the mouse. **Live** follows the flight, **All** shows all of it.

- **View**: save the values you picked as a named view (**Save this view**), and pick it again later.
- **Save as a picture**: the curves as an image.
- The panel also shows a sheet of the aircraft you're flying (*Flying now:* … with **Open this vehicle**).

## Recording

1. Click **Record** (or press the **Record key** set in My overlay → Behaviour). The overlay shows `REC` while recording.
2. Fly. Recording keeps going from the hangar to the next flight until you stop it.
3. **Stop recording**: the log is saved as a CSV file in `user/logs` (**Open the logs folder**). It opens in Excel.
4. Pick a recorded log to replay it here, or delete it.

Logs also keep your place on the map (the game's own map marker: position and heading).

## Flight report

With a recorded log picked: **Flight report** - flight time, top speed (IAS), top Mach, highest altitude, best climb
rate, highest G, best turn rate, best **sustained turn** (level under 2 m/s of climb, speed steady under 0.5 m/s² of
acceleration, over 1.5 G, for 3 s or more), time to climb to 1,000 … 11,000 m, and fuel used. Hover a value for the speed
and altitude it happened at. Times to climb count from the start of the log.

![A recorded log with its flight report and curves](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/flight-data-report.png)

## Export for Tacview

With a recorded log picked: **Export for Tacview** writes your flight as a Tacview `.txt.acmi` file, your own aircraft only.
The pitch comes from the climb angle plus the angle of attack.

## Cockpit window

**Cockpit window** (Windows only) opens your aircraft's instruments in a window of their own, for a second screen: speed, altitude,
climb rate and G as dials, plus Mach, angle of attack, heading, throttle, fuel, gear and flaps, updated four times a second.
Its **HUD** button fills it with the [Fighter HUD](Fighter-HUD) instead. It shows what the game reports about your own
aircraft, nothing else.

## How it works underneath

The same local data as the overlay: the game's `127.0.0.1:8111` page (`/state`, `/indicators`, and the map marker),
read on your PC at the rate set in My overlay → Behaviour → Timing (on Linux, without My overlay: once a second, five times
a second during a Test bench run). Values the game doesn't send directly (turn time,
rate and radius, horizontal speed, acceleration, specific excess power, total thrust, thrust/weight, fuel use, fuel time and
range left) are worked out from the ones it does. Pitch, bank and heading come from `/indicators`: `N/A` while it's blank.
WTFTD flips the game's pitch so that it reads positive nose up.

The [Test bench](Test-bench) opens its runs here, with their report and Tacview file.

## Limits

- Windows and Linux, hidden on macOS. On Linux it was checked against a stand-in for the game's page, not yet with the
  game played there; the cockpit window stays Windows only.
- Thrust/weight reads a little high when loaded (the game doesn't tell the weapons' mass); turn time assumes a level turn.
- The roll isn't exported to Tacview (the game's sign isn't checked), and the export was never opened in Tacview itself. A
  helicopter is exported as a fixed-wing aircraft.
- Logs recorded before 0.21.0 have no map position and keep the old pitch sign.
- Tanks and ships aren't checked in game yet. The cockpit window is in English only.

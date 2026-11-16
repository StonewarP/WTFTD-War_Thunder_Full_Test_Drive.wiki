
**Where:** In flight → **Flight data**. **Windows and Linux.**

What the game reports while you fly, as live curves; a recorder that writes CSV logs for Excel; a flight report, an export
for Tacview, and a cockpit window for a second screen. It works in aircraft and helicopters, and in tanks and ships.

![Flight data live: the aircraft flown and its breaking limits, four curves over the last minute, a saved view and the values to pick](images/flight-data-live.png)

*A made-up flight for this picture.*

## Live curves

Fly with this tab open: the curves start by themselves (*Waiting for a flight* until then, *In flight* once the game
sends your aircraft's numbers).

- **Live** in the first list is the flight under way; the same list holds your recorded logs.
- **1 min**, **5 min**, **30 min** or **All**: how much of the flight the curves show (they keep its last 3,600 readings: an hour at
  the default rate).
- Pick the values under the chart, grouped as in My overlay (Speed; Gear, flaps, airbrake; Flight; Engine and fuel; My
  stats): speed, altitude, G, turn time, fuel use… the same values as [My overlay](My-overlay-and-alarms#lines). A
  picked value lights up; click it again to drop it. Each value gets its own strip on a shared time axis, with its
  lowest and highest number on the left and its latest one on the right; hover the chart for the value at that moment.
- **View**: type a name and **Save this view** to keep the values and the span you picked, then pick it again from the
  list; its bin deletes it. Views are kept in this browser profile.
- **Save as a picture**: the curves as a PNG image.
- **Flying now:** the aircraft you're in, with its **Breaking limits** (max speed, max Mach, gear, engines, fuel
  capacity, empty mass, flaps) and **Open this vehicle**.

## Recording

1. Click **Record** (or press the **Record key** set in My overlay → Behaviour). The bar says *Recording:* and the file's
   name, and the overlay's `REC` line shows while recording.
2. Fly. Recording keeps going from the hangar to the next flight until you stop it.
3. **Stop recording**: the log is saved as a CSV file in `user/logs` (**Open the logs folder**), named after the aircraft
   and the time, `f_15a-2026_11_16_22_47_53.csv`. It opens in Excel.
4. Pick a recorded log in the first list to see its curves and its report here; its bin deletes it.

![Recording: Stop recording and the file being written](images/flight-data-recording.png)

Logs also keep your place on the map (the game's own map marker: position and heading).

## Flight report

With a recorded log picked: **Flight report** - flight time, top speed (IAS), top Mach, highest altitude, best climb
rate, highest G, best turn rate, best **sustained turn** (level under 2 m/s of climb, speed steady under 0.5 m/s² of
acceleration, over 1.5 G, for 3 s or more), time to climb to 1,000 … 11,000 m, and fuel used. Hover a value for the speed
and altitude it happened at. Times to climb count from the start of the log.

![A recorded log with its flight report and curves](images/flight-data-report.png)

## Export for Tacview

With a recorded log picked: **Export for Tacview** writes your flight as a Tacview `.txt.acmi` file, your own aircraft only.
The pitch comes from the climb angle plus the angle of attack.

## Cockpit window

**Cockpit window** opens your aircraft's instruments in a window of their own, for a second screen: IAS, altitude, climb
rate and G as dials (the IAS dial red from 93 % of the aircraft's max speed, the G dial from 9 G), then Mach, angle of
attack, heading, throttle, fuel %, range left, turn rate, specific excess power, and gear, flaps and airbrake (*UP*, or
how far out they are), updated four times a second. Its **HUD** button fills it with the [Fighter HUD](Fighter-HUD)
instead. It shows what the game reports about your own aircraft, nothing else (*Not flying* until the next flight).

![The cockpit window: four dials and the aircraft's other numbers](images/flight-data-cockpit.png)

![The cockpit window's HUD button: the Fighter HUD filling the window](images/flight-data-cockpit-hud.png)

## How it works underneath

The same local data as the overlay: the game's `127.0.0.1:8111` page (`/state`, `/indicators`, and the map marker),
read on your PC while this tab is open, a recording runs or My overlay is on: every **Read the game every** ms of My
overlay → Behaviour → Timing (100 ms by default). The curves and the logs keep a reading every **Curves and logs every**
ms (1,000 ms by default), five a second during a [Test bench](Test-bench) run. Values the game doesn't send directly
(turn time, rate and radius, horizontal speed, acceleration, specific excess power, total thrust, thrust/weight, fuel
use, fuel time and range left) are worked out from the ones it does. Pitch, bank and heading come from `/indicators`:
`N/A` while it's blank. WTFTD flips the game's pitch so that it reads positive nose up.

The [Test bench](Test-bench) opens its runs here, with their report and Tacview file.

## Limits

- Windows and Linux, hidden on macOS. On Linux it was checked against a stand-in for the game's page, not yet with the
  game played there.
- Thrust/weight reads a little high when loaded (the game doesn't tell the weapons' mass); turn time assumes a level turn.
- The roll isn't exported to Tacview (the game's sign isn't checked), and the export was never opened in Tacview itself. A
  helicopter is exported as a fixed-wing aircraft.
- Logs recorded before 0.21.0 have no map position and keep the old pitch sign.
- Tanks and ships aren't checked in game yet.

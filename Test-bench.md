
**Where:** In flight → **Test bench**, or the button in an aircraft's or helicopter's panel. **Windows and Linux.**

Hard numbers on an aircraft or helicopter, measured in the game instead of read from the stat card. You fly a guided
test; WTFTD reads the results from the game and keeps only the valid stretches. It sends nothing to the game: you do the
flying.

![The Test bench page: the test, the aircraft, and In flight while a top speed run is held](images/test-bench.png)

*Made-up runs and readings for the pictures on this page.*

## The tests

| Test | What it measures | What you do |
|---|---|---|
| **Top speed** | Level flight at full power, until the speed stops rising | Hold the altitude, wings level, gear and flaps up, full throttle (WEP or afterburner); 20 steady seconds make a result |
| **Climb** | Climb rate by altitude, time to altitude | Full throttle, climb at the speed asked and keep it all the way up |
| **Sustained turn** | 360° time, radius and G at a held speed | A level turn at the altitude and speed asked, for at least one full circle |
| **Acceleration** | Time between two speeds | Level, below the first speed, open the throttle fully until you pass the second |
| **Hard turn** | Speed lost in half a circle | Pull as hard as the aircraft allows through half a circle, keeping the height |
| **Stall speed** | The slowest level flight, engine at idle | Throttle to idle, raise the nose little by little to hold the height until the aircraft sinks |

Helicopters get top speed, climb and acceleration (the other tests are greyed out).

## How to use it

1. **The test**: pick one. Its numbers come under the aircraft: *Altitude, m* (all tests), *Speed, km/h* (climb,
   sustained turn, hard turn), *From, km/h* and *To, km/h* (acceleration). They start at values for the kind of
   aircraft (propeller, jet, helicopter); the second speed must be above the first.
2. **The aircraft**: type an aircraft or helicopter in **Aircraft or helicopter** and pick it, then its **Loadout**,
   **Upgrades** (*Stock* or *All upgrades*) and **Fuel** (5 to 100 %, with its mass in kg). An aircraft with
   modifications or cheats in its saved setup shows *Not comparable with stock*: the mission uses them, and its results
   stay apart.
3. **Create the mission**. A message says *Mission created*, with **Launch War Thunder**. In the game: **Single missions → User missions**, the
   mission titled `Test bench: <vehicle>, <test>, <altitude>`. Its description says what to do, and so does the page.
4. **In flight**: the page says *Mission ready* until you fly it, then *Recording* (*Game paused: this time doesn't
   count* during a pause). Green or orange marks say what holds (*Full throttle*, *Throttle at idle*, *Gear up*, *Flaps
   up*, *Airbrake in*, *Wings level*, *Banked*, *Level flight*, *Climbing*, *Steady speed*), and *Valid for … of … s*
   how long they have all held. Your IAS, altitude, climb rate, throttle, bank and G show under them, and a green mark
   with what's already measured in this flight.
5. Leave the mission when you are done. WTFTD finds the valid stretches by itself: **Last flight** gives the result, and
   **Refused stretches** say when, for how long and why the others were refused (throttle opened too late, speed never
   settled, altitude changed too much, held too short, no hard pull…). Fly it again for another try: the test stays
   armed until you create another mission, or **End the test**.

![After a flight: the result kept and the stretches refused, with their reason](images/test-bench-last-flight.png)

## Results

Results are saved by aircraft, loadout and game version. Pick a test above the chart, and **All aircraft** or one of
them. Top speed, climb and sustained turn draw curves in the look of [Flight data](Flight-data): top speed (TAS) by
altitude, climb rate by altitude, turn time by speed (IAS); hover a point for its numbers. Tick runs in the table
(**Show on the chart**, up to five) to lay them over each other; the latest one is ticked the first time. The game's stat
card shows as a dashed line or a diamond in the run's colour, and a run of a custom vehicle or with cheats as a dotted
line.

The table lists each run: **Vehicle**, **Measured** (the result, and how many points), **Stat card** (the card's number
and the gap to it), **Conditions** (fuel, loadout, upgrades, altitude flown, game version), **Date**, a **Flight data**
button that opens the run's recording with its report and Tacview file, and a bin to delete it.

![Top speed results: two aircraft laid over each other, their stat cards as diamonds](images/test-bench-results.png)

![Sustained turn results: turn time by speed, the stat card as a dashed line, and a run's Flight data button](images/test-bench-turn.png)

Results also show in the **Compare** table (measured rows) and as a quiet **Measured** block in the vehicle panel, with a
**Test bench** button.

## How it works underneath

WTFTD writes a user mission: an air start at the right height and speed, at noon in clear weather, over an open map of
sea and islands, nobody else, with the test in its description. While you fly it, the app only reads the game's local
data on `127.0.0.1:8111` - your own aircraft's values - and records them, five readings a second. When you leave, it
checks every stretch of the recording against the test's rules. **It presses no key and sends no input of any kind.**
Results are kept in `user/bench.json`.

## Limits

- **Not flown in the game yet**: the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md)
  lists what to check (IAS or TAS, thresholds, pauses, helicopters…).
- The stall speed is where level flight at idle gives way, not the wing's stall: the game's instructor can hold the nose up.
- A custom vehicle or a run with cheats or modifications is marked *Not comparable with stock* and stays out of Compare.
- After a crash, the map respawns you at its own height, not the test's.
- Windows and Linux, hidden on macOS. On Linux a whole run was checked against a stand-in for the game's page only.

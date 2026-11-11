
**Where:** In flight → **Test bench**, or the button in an aircraft's or helicopter's panel. **Windows and Linux.**

Hard numbers on an aircraft or helicopter, measured in the game instead of read from the stat card. You fly a guided
test; WTFTD reads the results from the game and keeps only the valid stretches. It sends nothing to the game: you do the
flying.

![The Test bench page](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/test-bench.png)

## The tests

| Test | What it measures | What you do |
|---|---|---|
| **Top speed** | Level flight at full power, until the speed stops rising | Hold the altitude, wings level, gear and flaps up, full throttle (WEP or afterburner); 20 steady seconds make a result |
| **Climb** | Climb rate by altitude, time to altitude | Full throttle, climb at the speed asked and keep it all the way up |
| **Sustained turn** | 360° time, radius and G at a held speed | A level turn at the altitude and speed asked, for at least one full circle |
| **Acceleration** | Time between two speeds | Level, below the first speed, open the throttle fully until you pass the second |
| **Hard turn** | Speed lost in half a circle | Pull as hard as the aircraft allows through half a circle, keeping the height |
| **Stall speed** | The slowest level flight, engine at idle | Throttle to idle, raise the nose little by little to hold the height until the aircraft sinks |

Helicopters get top speed, climb and acceleration.

## How to use it

1. **The test**: pick one, and its numbers (*Altitude, m*, *Speed, km/h*, *From* / *To*).
2. **The aircraft**: pick an aircraft or helicopter, a loadout and the fuel.
3. **Create the mission**. In the game: **Single missions → User missions**, the mission titled
   `Test bench: <vehicle>, <test>, <altitude>`. Its description says what to do.
4. **In flight**: the page says what to do and what holds (*Full throttle*, *Gear up*, *Flaps up*, *Wings level*, *Level
   flight*, *Steady speed*…), *Recording*, and *Valid for … s*. A pause doesn't count.
5. Leave the mission when you are done. WTFTD finds the valid stretches by itself and says why it refused the others
   (throttle opened too late, speed never settled, altitude changed too much, held too short, no hard pull…).

## Results

Results are saved by aircraft, loadout and game version, as curves in the look of [Flight data](Flight-data): top speed by
altitude, climb by altitude, turn time by speed. Tick runs in the table to lay them over each other; the game's stat card
shows as a dashed line or a diamond. Each result states its fuel, loadout, altitude and modifications.

Results also show in the **Compare** table (measured rows) and as a quiet **Measured** block in the vehicle panel, and a run
opens in Flight data with its report and Tacview file.

## How it works underneath

WTFTD writes a user mission: an air start at the right height and speed, clear weather, an open map, nobody else, with the
test in its description. While you fly it, the app only reads the game's local data on `127.0.0.1:8111` - your own
aircraft's values - and records them. When you leave, it checks every stretch of the recording against the test's rules.
**It presses no key and sends no input of any kind.** Results are kept in `user/bench.json`.

## Limits

- **Not flown in the game yet**: the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md)
  lists what to check (IAS or TAS, thresholds, pauses, helicopters…).
- The stall speed is where level flight at idle gives way, not the wing's stall: the game's instructor can hold the nose up.
- A custom vehicle or a run with cheats or modifications is marked *Not comparable with stock* and stays out of Compare.
- After a crash, the map respawns you at its own height, not the test's.
- Windows and Linux, hidden on macOS. On Linux a whole run was checked against a stand-in for the game's page only.

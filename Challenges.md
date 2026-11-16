
**Where:** My missions → **Challenges**.

Scored missions for the vehicle you picked: a goal in the game's objectives, a timer, a real win or failure, three
difficulties, no cheats. Your best times come back into the tab.

![The Challenges tab with a tank picked, Normal difficulty and two best times](images/challenges.png)

## The tab

- **Vehicle**: the vehicle of the bottom bar. A click opens it in Vehicles (or the search, with none picked).
- **Easy**, **Normal**, **Hard**: the difficulty of every challenge below. Each row's rule follows it.
- The challenges, by kind of vehicle (**Ground**, **Aircraft**, **Helicopters**, **Ships**), the picked vehicle's kind
  first. Each row:
  - its name and its result for this vehicle and difficulty: *Best {time}*, *Done* (Missile evasion: surviving takes
    the whole time) or *No result yet*;
  - its exact rule (number of targets, distances, time) for the difficulty chosen;
  - the map (a list: the row remembers your choice);
  - **Create mission**, and **Share**. Both are off for a vehicle the challenge isn't made for (the button says *For:
    {kinds}*).
- **My results**: see [below](#results).

## The challenges

| Challenge | For | Goal | Maps |
|---|---|---|---|
| **Firing range** | Tanks | Destroy the trucks at known distances, within the time | Shooting Range, Rocky Canyon, Falkland Islands |
| **Moving targets** | Tanks | Destroy the trucks driving back and forth at a distance, within the time | Shooting Range, Rocky Canyon, Falkland Islands |
| **Hold the line** | Tanks | Destroy waves of tanks of your battle rating coming at you, within the time | Shooting Range, Rocky Canyon, Falkland Islands |
| **Gate course** | Aircraft | Fly through the gates in order before the timer ends | El Alamein, Falkland Islands, Rocky Canyon |
| **Bombing run** | Aircraft | Destroy the trucks 8 km ahead, within the time | El Alamein, Falkland Islands, Rocky Canyon |
| **Air defence** | Aircraft | Shoot down waves of fighters of your battle rating, within the time | El Alamein, Falkland Islands, Rocky Canyon |
| **Missile evasion** | Aircraft | Stay alive against the missiles of MiG-29s for the time given | El Alamein, Falkland Islands, Rocky Canyon |
| **Helicopter range** | Helicopters | Destroy the trucks at a distance, within the time | Shooting Range, Rocky Canyon, Falkland Islands |
| **Naval gunnery** | Ships and boats | Sink the boats within the time | ICE Port, Green Mountains Gulf |

What each difficulty asks:

| Challenge | Easy | Normal | Hard |
|---|---|---|---|
| **Firing range** | 3 trucks, 300 to 900 m, 3:00 | 4 trucks, 400 to 1400 m, 2:30 | 5 trucks, 500 to 1400 m, 2:00 |
| **Moving targets** | 2 trucks, 400 to 600 m, 20 km/h, 3:00 | 3 trucks, 500 to 1000 m, 30 km/h, 3:00 | 4 trucks, 500 to 1400 m, 40 km/h, 3:00 |
| **Hold the line** | 2 waves of 2 tanks, 5:00 | 3 waves of 2 tanks, 7:00 | 4 waves of 3 tanks, 10:00 |
| **Gate course** | 6 gates, within 400 m | 8 gates, within 300 m, 100 m up and down | 10 gates, within 200 m, 200 m up and down |
| **Bombing run** | 4 trucks, 5:00 | 6 trucks, 4:00 | 8 trucks, 3:00 |
| **Air defence** | 2 waves of 1 fighter, 5:00 | 3 waves of 2 fighters, 7:00 | 4 waves of 2 fighters, 10:00 |
| **Missile evasion** | 1 MiG-29, 1:00 | 2 MiG-29, 1:30 | 3 MiG-29, 2:00 |
| **Helicopter range** | 3 trucks, 800 to 1400 m, 4:00 | 4 trucks, 800 to 1400 m, 3:30 | 5 trucks, 800 to 1400 m, 3:00 |
| **Naval gunnery** | 2 boats, 5:00 | 3 boats, 4:00 | 4 boats, 3:00 |

The gate course: fly within that distance of each gate; the next one is marked on the map and the HUD, with a *Gate {n}
of {total}* message as you pass. Its time comes from the course length and your vehicle's top speed (between 2 and 20
minutes). The enemy tanks and fighters are picked near your vehicle's battle rating.

## How to use it

1. Pick the vehicle (it goes into the bottom bar).
2. In Challenges, pick the difficulty, a challenge's map on its row, and click **Create mission**.
3. Keep WTFTD open, and turn on **Autosave Replays** in the game (Options → Replays and Spectator Mode).
4. In the game: **Single missions → User missions**, the mission titled
   `Challenge: <name> (<difficulty>) - <vehicle> - <map>`. Its goal shows in the game's objectives and its description.
5. **Quick radio message 7** restarts the mission.
6. When you win or fail, the result shows in the tab a few seconds later: the row's *Best …* chip and **My results**.
   **Play again** creates the mission again in one click.

A challenge can be [shared](Setups-and-sharing#share-and-import): your friend gets its vehicle, map and difficulty
chosen. Finished challenges also show in [My battles](My-battles) with the test missions.

## Results

![My results: challenge, difficulty, vehicle, map, best time, wins and tries](images/challenges-results.png)

**My results** lists each challenge you played, by difficulty and vehicle: **Challenge**,
**Difficulty**, **Vehicle**, **Map**, **Best time** (*Done* for Missile evasion, a dash with no win yet), **Won**, **Tries**,
and **Play again**. Under it: *A result is saved while WTFTD is open during the mission. With Autosave Replays on, the
replay then gives the exact time: without it, a pause in the mission counts in your time.*

## How it works underneath

WTFTD writes a user mission on the chosen map, with an objective, a timer and win and failure triggers whose blocks are
copied from the game's own missions; it knows what stands where on each map to place the targets, and puts them
on the ground with the map's heights. The gates are the game's single-mission waypoints. While the mission runs, WTFTD reads
the state of your mission's objective on the game's local page (`127.0.0.1:8111/mission.json`), then the replay gives the
exact time. Results are kept in `user/challenges.json`. The mission file is `wtftd_ch-<challenge>-<difficulty>-<vehicle>.blk`,
listed in [My missions](My-missions) with the others.

## Limits

- **None of the challenges has been played in the game yet**: the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md)
  lists what to check (targets placed right, MiG-29s firing missiles, fair time for the gates…).
- A result is saved only while WTFTD is open during the mission. Without Autosave Replays, a pause in the mission counts
  in your time.
- Targets are placed with the game's heightmaps: trees and buildings aren't taken into account.
- The game's race triggers are left out: only its multiplayer missions use them.
- Cheats are off in challenges (your crew settings stay).

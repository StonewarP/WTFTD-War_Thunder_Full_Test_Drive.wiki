
**Where:** My missions → **Challenges**.

Scored missions for the vehicle you picked: a goal in the game's objectives, a timer, a real win or failure, three
difficulties, no cheats. Your best times come back into the tab.

![The Challenges tab](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/challenges.png)

## The challenges

| Challenge | For | Goal |
|---|---|---|
| **Firing range** | Tanks | Destroy the trucks at known distances, within the time |
| **Moving targets** | Tanks | Destroy the trucks driving back and forth at a distance, within the time |
| **Hold the line** | Tanks | Destroy waves of tanks of your battle rating, within the time |
| **Gate course** | Aircraft | Fly through the gates in order before the timer ends |
| **Bombing run** | Aircraft | Destroy the trucks 8 km ahead, within the time |
| **Air defence** | Aircraft | Shoot down waves of fighters of your battle rating, within the time |
| **Missile evasion** | Aircraft | Stay alive against the missiles of MiG-29s for the time given |
| **Helicopter range** | Helicopters | Destroy the trucks at a distance, within the time |
| **Naval gunnery** | Ships and boats | Sink the boats within the time |

Each row says what it needs (*For: …*) and its exact rule (number of targets, distances, time) for the difficulty chosen:
**Easy**, **Normal** or **Hard**.

## How to use it

1. Pick the vehicle (it goes into the bottom bar).
2. In Challenges, pick a challenge's map and difficulty on its row, and click **Create mission**.
3. Keep WTFTD open, and turn on **Autosave Replays** in the game (Options → Replays and Spectator Mode).
4. In the game: **Single missions → User missions**, the mission titled
   `Challenge: <name> (<difficulty>) - <vehicle> - <map>`. Its goal shows in the game's objectives and its description.
5. **Quick radio message 7** restarts the mission.
6. When you win or fail, the result shows in the tab a few seconds later: the row's *Best …* chip and **My results**
   (challenge, difficulty, best time, tries). **Play again** creates the mission again in one click.

A challenge can be [shared](Setups-and-sharing#share-and-import): your friend gets its vehicle, map and difficulty
chosen. Finished challenges also show in [My battles](My-battles) with the test missions.

## How it works underneath

WTFTD writes a user mission on the chosen map, with an objective, a timer and win and failure triggers whose blocks are
copied from the game's own missions; it knows what stands where on each map to place the targets, and puts them
on the ground with the map's heights. The gates are the game's single-mission waypoints. While the mission runs, WTFTD reads
the state of your mission's objective on the game's local page (`127.0.0.1:8111/mission.json`), then the replay gives the
exact time. Results are kept in `user/challenges.json`.

## Limits

- **None of the challenges has been played in the game yet**: the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md)
  lists what to check (targets placed right, MiG-29s firing missiles, fair time for the gates…).
- A result is saved only while WTFTD is open during the mission. Without Autosave Replays, a pause in the mission counts
  in your time.
- Targets are placed with the game's heightmaps: trees and buildings aren't taken into account.
- The game's race triggers are left out: only its multiplayer missions use them.
- Cheats are off in challenges.

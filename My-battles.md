
**Where:** In flight → **My battles**, or your name in the top bar.

Your own battle history, read from the replays the game saves on your PC: date, map, game mode, vehicle, result, time
played, kills, deaths, assists, score, damage, AI vehicles destroyed.

![My battles: totals, a summary by vehicle and the list of battles](https://raw.githubusercontent.com/wiki/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/images/my-battles.png)

*Made-up battles for this picture: your own page shows what your replays say.*

## Before you start

In the game, turn on **Options → Replays and Spectator Mode → Autosave Replays**: each battle is then saved, and listed
here.

## How to use it

- Battles are listed newest first, with totals on top - **Battles** (won, lost, left), **Win rate**, **Kills per death**,
  **Time played** - and a summary **By vehicle**, for what the filters show.
- Filter by **game mode**, **vehicle**, **map**, dates (**From**, **To**) and **result**.
- A vehicle opens its panel; a map opens that map.
- **Test drives and missions**: a switch shows them too (hidden by default), including finished [Challenges](Challenges).
- **Teamkilled by**: the teammates who shot you down, how many times, when and where.
- Your name and squadron tag stand in the top bar like an account name; a click opens My battles.
- Vehicles found here are offered in [My hangar](My-hangar) to mark as owned (never marked for you).
- Your stats can go in a line of [My overlay](My-overlay-and-alarms).

## How it works underneath

WTFTD reads the header and the results at the end of the game's `Replays\*.wrpl` files, read only, once each; then the
page opens at once. A replay's results name every player of the battle: **only your own name, squadron tag and numbers
are kept**, in `.cache\battles.json`. Nobody else's name or numbers are kept or shown.

Teamkills: the game's battle log says who shot you down (while My overlay is on), then your replay says which team they
were on. Only a teammate's name is kept, in `user\teamkills.json`, on your PC, so you can report them in the game if you
want; enemies are dropped. Nothing leaves your PC.

## Limits

- The game keeps its last **100** autosaved replays: older battles leave the list. To keep one, rename it in the game's
  Replays screen.
- A replay doesn't hold the result of a battle you left before the end: it shows as *Left* and doesn't count in the win
  rate.
- A battle with several vehicles counts for each of them: the replay doesn't say which one made the kills.
- A replay being written, damaged or of an unknown kind is skipped (and counted as not read).
- Teamkills count from now on, not on past battles, and need My overlay on and Autosave Replays.
- No repair bill or reward: a replay doesn't say what was earned or paid.
- Checked on Air RB replays and test drives; Arcade, Simulator, ground and naval battles, custom battles and events are still
  on the [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md).


**Where:** In flight → **My battles**, or your name in the top bar.

Your own battle history, read from the replays the game saves on your PC: date, map, game mode, vehicle, result, time
played, kills, deaths, assists, score, damage, AI vehicles destroyed.

![My battles: the filters, the totals, a summary by vehicle, Teamkilled by and the list of battles](images/my-battles.png)

*Made-up battles for this picture: your own page shows what your replays say.*

## Before you start

In the game, turn on **Options → Replays and Spectator Mode → Autosave Replays**: each battle is then saved, and listed
here. Without a replay the page says so (*No replay in the game's Replays folder*), and without the game's folder it
asks you to choose it in [Settings](Settings).

## How to use it

- **Totals**, for what the filters show: **Battles** (won, lost, left), **Win rate** (of the battles with a result),
  **Kills per death** (kills, deaths) and **Time played** (and the average battle).
- **By vehicle**: for each vehicle, its **Battles**, **Won**, **Kills** and **Deaths**, the most played first.
- **Battles**: the list, newest first, with **Date**, **Map**, **Game mode**, **Vehicle**, **Result** (*Won*, *Lost*,
  *Left*), **Time played**, **Kills** (a small `+2` after them: AI vehicles destroyed, apart from the kills per death),
  **Deaths**, **Assists**, **Score** and **Damage** (the game's two damage columns: ships, then zones and bases).
- The filters, on top: **game mode** (*All game modes*, *Aircraft RB*, *Ground RB*…), **vehicle**, **map**, dates
  (**From**, **To**) and the result (**All**, **Won**, **Lost**, **Left**). Totals and the summary follow them.
- **Test drives and missions**: a switch shows them too (hidden by default), as *Test or mission*, including finished
  [Challenges](Challenges).
- A vehicle opens its panel; a map opens that map.
- **Teamkilled by**: the teammates who shot you down, how many times (**Times**), the **Last time** and the **Map**
  (*Nobody so far.* until then).
- Your name and squadron tag stand in the top bar like an account name; a click opens My battles.
- Vehicles found here are offered in [My hangar](My-hangar) to mark as owned (never marked for you).
- Your stats can go in a line of [My overlay](My-overlay-and-alarms).

![Filtered to the Aircraft RB battles won: the totals and the summary follow the filters](images/my-battles-filters.png)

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

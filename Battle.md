# Battle

**Where:** In flight → **Battle**.

The game's **chat** and **battle log**, live, in their own tab — handy on a second screen.

## How to use it

1. Open the tab while the game runs: it says *Game connected* (or *Game not running*).
2. Read the **Chat** and the **Battle log**. **Filter** keeps the lines with the words you type; **Text size** sets the
   size; **Clear** empties the view.
3. **Save to a text file** keeps the chat and the battle log in a text file in `user/logs` (off by default).

## How it works underneath

WTFTD reads the chat and the battle log the game publishes on its local page (`127.0.0.1:8111`), on your PC. It only
reads them: nothing is sent anywhere, and nothing is written into the game. These are the lines you see in the game
yourself.

The battle log is also what [My overlay](My-overlay-and-alarms) uses to count your kills and deaths of the battle under
way (only the lines that name you), and to spot an aircraft of yours breaking up in the air.

## Limits

- Checked on a real flight's battle log; the chat of a real battle (team, all, squad lines), kills and damage in several
  languages, and a game restart with the tab open are still on the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md).

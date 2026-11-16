
**Where:** In flight → **Battle**.

The game's **chat** and **battle log**, live, in their own tab - handy on a second screen.

![The Battle tab: the chat on the left, the battle log on the right](images/battle.png)

*Made-up players and lines for this picture.*

## How to use it

1. Open the tab while the game runs: it says *Game connected* (or *Game not running*). New lines come in every second
   and a half.
2. Read the **Chat** and the **Battle log**, side by side. Each line starts with the battle's time; a chat line shows
   its channel (*All*, *Team*, *Squad*…) and who wrote it, an enemy's name in another colour. The battle log puts the
   game's events and its kill and damage lines in the order they happened. Scrolled up to older lines, the view stays
   there; at the bottom, it follows the new ones.
3. The bar above them:
   - **Filter**: keeps the lines with the words you type (in the name or the text), in both lists.
   - **Text size**: a slider, 11 to 26 px, kept in this browser.
   - **Save to a text file** (off by default): keeps the chat and the battle log in a text file a day,
     `battle-<date>.txt` in `user/logs`, each line once. It goes on while you're on WTFTD's other tabs, as long as its
     window is open.
   - **Open the logs folder**: that folder.
   - **Clear** (top right): empties the view, not the game's chat, nor the text file.

## How it works underneath

WTFTD reads the chat and the battle log the game publishes on its local page (`127.0.0.1:8111`), on your PC: only what's
new since it last asked. It only reads them: nothing is sent anywhere, and nothing is written into the game. These are the
lines you see in the game yourself. A game started again numbers its lines from 1: the view then starts over. The view
keeps the last 2,000 lines of each list.

The battle log is also what [My overlay](My-overlay-and-alarms) uses to count your kills and deaths of the battle under
way (only the lines that name you), and to spot an aircraft of yours breaking up in the air.

## Limits

- Checked on a real flight's battle log; the chat of a real battle (team, all, squad lines), kills and damage in several
  languages, and a game restart with the tab open are still on the
  [in-game checklist](https://github.com/StonewarP/WTFTD-War_Thunder_Full_Test_Drive/blob/main/docs/ingame-checklist.md).

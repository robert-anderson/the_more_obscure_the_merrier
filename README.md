# The More Obscure, the Merrier

Give each contestant a pen and paper. Choose a host to run the quiz on a screen everyone can see. The aim is to write down a correct answer that nobody else thinks of.

Open **index.html** in a browser. Keep the JavaScript files and pictures alongside it. No server or installation is needed.

## Playing a round

1. Check the names and shortcut keys on screen. The defaults are Bob (**B**) and Emily (**E**). The host can add or remove contestants with the person buttons and change the timer or base points with the clock button.
2. Select **Go to question 1**. The countdown starts immediately. **Each contestant has 20 seconds by default to write down one answer in secret.**
3. At **Time’s up · Pens down**, everyone stops writing. Have everyone show their paper before the host selects **Show answers**.
4. The host clicks an answer or uses ↑ and ↓ to highlight it, then presses the contestant’s key. If two people wrote the same answer, press both keys on the same row. Leave wrong or blank answers unassigned.
5. Select **Continue** to see scores. Use **Edit answers** to correct a mistake. Continuing to the next question starts its timer immediately. The highest total after the last question wins.

## Marking tips

- Press **/** to search, type part of an answer, then press **Enter** before using contestant keys. **Esc** clears the filter.
- Press the same key on the same row to undo a mark, or on a different row to move it.
- Use **Add correct answer** for a valid answer missing from the list. Choose its rarity, then assign the contestant’s key.

## Scoring

A correct answer earns **2 points** by default. Only answers given by a single contestant earn a rarity bonus. Open **Scoring** to see the current totals.

| Rarity | Bonus |
| --- | ---: |
| Obvious | 0 |
| Familiar | +1 |
| Unusual | +2 |
| Obscure | +3 |
| Inspired | +4 |

For example, if Bob and Emily both write the same Obscure answer, each gets 2 points. If only Emily writes it, she gets 5 points.

## Preparing another quiz

Reloading resets the session, including scores and any changes made on screen. To change the defaults, edit [questions.js](questions.js) and [contestants.js](contestants.js) before playing. The [quiz editing skill](skills/yuletide-quiz/SKILL.md) explains both formats.

# The More Obscure, the Merrier

Give each contestant a pen and paper. Choose a host to run the quiz on a screen everyone can see. The aim is to write down a correct answer that nobody else thinks of.

Open **index.html** in a browser. Keep the JavaScript files and pictures alongside it. No server or installation is needed.

## Resuming a game

Copy or bookmark the full URL to save the current game. The part beginning with `#quiz=` updates automatically as you play. Reopening a saved URL restores the roster, settings, round, recorded answers and scores. The countdown continues while the page is closed. Unsubmitted text is discarded.

Keep the same questions and their order. When moving between computers, open the local copy of `index.html` with the saved `#quiz=…` fragment appended. Custom photos should be stored in the quiz folder or a subfolder. Anyone with the URL can read and change the game data. Open `index.html` without the fragment for a fresh quiz.

## Playing a round

1. Check the names and photos on screen. The defaults are Bob, Emily and Tiny Tim. The host can add or remove contestants with the person buttons and change the timer or base points with the clock button.
2. Select **Go to question 1**. The countdown starts immediately. **Each contestant has 20 seconds by default to write down one answer in secret.**
3. At **Time’s up · Pens down**, everyone stops writing. Have everyone show their paper before the host selects **Enter answers**.
4. For each contestant, type any part of their answer. Select a match with ↑ or ↓ and press **Enter** to record it and move on. For an incorrect or missing answer, press **Enter** with the field empty.
5. If there are no matches and the answer is valid, press **Enter** and choose its obscurity by clicking or pressing **1** (Obvious) through **5** (Inspired). This records the answer and makes it available to subsequent contestants.
6. Review the full list and select **Continue** to see scores. **Edit answers** revisits each contestant. Press **Enter** to keep a saved answer or replace it by typing. Continuing to the next question starts its timer immediately. The highest total after the last question wins.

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

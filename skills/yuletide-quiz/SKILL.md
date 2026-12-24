---
name: yuletide-quiz
description: Add or revise questions for “The More Obscure, the Merrier”, answer ratings and marking rules, or configure default contestants, keys and portraits. Use for quiz content changes, not general interface work.
---

# Maintain The More Obscure, the Merrier

Work from the folder containing index.html. Preserve the JavaScript globals so the quiz can open directly from disk. Keep unrelated entries and their order intact.

## Add a question

Insert an object into the existing `window.quizQuestions` array in `questions.js`. Separate objects with commas. Array order determines play order. Check for duplicate questions before adding one.

```js
{
  "category": "christmas",
  "question": "a word in the title ‘The Twelve Days of Christmas’",
  "answers": [
    ["Christmas", 1],
    ["Twelve", 2],
    ["Days", 4],
    ["The", 7],
    ["of", 9]
  ],
  "caveats": "Accept any one word in the title, including the article and preposition."
}
```

- Use `christmas`, `local` or `general`. Complete the on-screen prompt “Write down…” with a non-empty phrase.
- Supply at least one pair of answer text and integer obscurity rating. Keep labels unique after trimming and ignoring case. Group alternative spellings on one row so shared answers score correctly.
- Estimate how likely players are to think of each answer. Use 1 for Obvious, 2–3 for Familiar, 4–6 for Unusual, 7–8 for Obscure and 9–10 for Inspired. These give unique answers 0–4 bonus points respectively.
- Use the optional `caveats` string to define the scope, season or exclusions. Verify changing facts and check coverage for finite sets.

## Configure contestants

Edit the existing `window.quizContestants` array in `contestants.js`. Each contestant needs all three fields.

```js
{ "name": "Bob", "keystroke": "B", "photo": "bob-cratchit.png" }
```

Use a non-blank name and a unique single ASCII letter or digit. Keys are case-insensitive. Set `photo` to a path relative to index.html, matching the filename’s case, or use an empty string for initials. Centre faces in square crops to suit circular frames. Use distinct filenames to preserve existing photos.

## Check the result

Open index.html and check the question count, roster, keys and portraits. If loading fails, compare entries with `readContestants` and `loadQuestions` in index.html. For a short test, set the timer to one second in the UI. Check that a unique answer earns its expected bonus and assigning a second contestant to that row removes the bonus for both. Reload to clear test scores.

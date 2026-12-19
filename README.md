# Ad-free Custom Sudoku App for iPhone

An ad-free sudoku game for phones, built as a single HTML file with no dependencies or build step.

## Features

- **Five difficulty levels** (Easy to Extreme). Every puzzle is generated on the device and has exactly one solution.
- **Notes on many squares at once.** Turn Notes on, tap or drag across squares, then tap a number to note it in all of them.
- **Hold a number key** to enter it the other way: as an answer while Notes is on, or as a note while Notes is off.
- **Hold a number on the board** to shade every row, column and box it covers. The unshaded squares are where it can still go. Selected squares where it can't go turn orange.
- **What if mode.** Test a guess: trial numbers show in purple and aren't checked or counted, contradictions (repeats, squares with no notes left) are flagged, and turning it off restores the board exactly.
- **No game over.** Mistakes are counted, there's no limit, and you can always undo.
- **Scoring** based on difficulty and time, with penalties for mistakes, and a top 10 list.
- **Arcade celebrations:** a short pixel-art fighter animation (power-up, energy beam, needle beam, spinning disc or ground smash) when you finish a number, row, column or box, and a giant sky orb when you finish the puzzle. Tap to skip; the timer pauses while it plays.
- Okabe–Ito colour-blind-safe palette, light and dark mode.

## Files

| File | What it is |
|---|---|
| `index.html` | The game |
| `skyscraper.html` | Illustrated guide to the skyscraper technique |
| `swordfish.html` | Illustrated guide to the swordfish technique |

## Running it

Open `index.html` in any modern browser. Progress and scores are kept in the browser's local storage. When it runs as a Claude artifact, it also syncs your current game and scores through the artifact's private storage.

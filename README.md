
# Tic Tac Toe

A two-player Tic Tac Toe game built with HTML, CSS and vanilla JavaScript. It has no frameworks, no dependencies and no build step, and it works offline.

## Getting started

1. Put `index.html`, `style.css` and `script.js` in the same folder.
2. Open `index.html` in a web browser.

## How to play

- Player X opens the first round. Players then take turns.
- Get three marks in a row, column or diagonal to win.
- If all nine squares fill up with no line, the round is a draw.

## Features

- Turn indicator and status messages
- Highlighted winning cells, strike line and confetti
- Scoreboard for X wins, O wins and draws
- Sound effects with a mute option
- Layouts for desktop, phone and landscape screens
- Scores and the mute setting are saved in the browser, where storage is allowed

## Buttons

| Button | What it does |
|---|---|
| **New Game** | Starts the next round, keeps the scores and switches who goes first |
| **Restart Game** | Replays the current round. A finished round's result is removed from the score |
| **Reset Scores** | Sets all scores to zero and returns to Round 1, with X starting |
| **Speaker icon** | Mutes or unmutes the sound |

## Keyboard controls

| Key | Action |
|---|---|
| `1` to `9` | Place a mark (left to right, top to bottom) |
| Arrow keys | Move between squares once one is focused |
| `Enter` or `Space` | Select the focused square or button |
| `N` | New Game |
| `R` | Restart Game |
| `M` | Mute or unmute |

## Project structure

```
tic-tac-toe/
├── index.html   Page structure
├── style.css    Theme, layout and animations
├── script.js    Game logic, sound, confetti and controls
└── README.md    This file
```

## Customising

- **Colours:** edit the variables under `:root` in `style.css` (`--x`, `--o`, `--accent`, `--bg`). Some glows and the confetti use fixed colour values, so search for `rgba(255,107,139`, `rgba(71,220,245` and `#ff6b8b`, `#47dcf5` too.
- **Sounds:** edit the `sounds` object in `script.js`. They are generated with the Web Audio API, so there are no audio files.

## Testing

Checked in Chromium with the network disabled: all 8 winning lines, a draw, occupied squares, score keeping and the main buttons, at several screen sizes. Sound output, Safari, Firefox and physical phones have not been tested.

# Pachisi

The old game with cowrie shells. Emperors played it with people as pieces.

**Play it: https://shineyrbl-byte.github.io/pachisi-chaupar/**

![Pachisi](screenshot.png)

## How to play

You and your partner in gold play against green and black. Throw six shells, bring in pieces with a 6, 10 or 25, and take all eight around the board and home. Everybody starts with one piece on the board, and with none there you may throw three times. Pieces on a cross are safe. The game is saved when you leave.

## How it works

The shells are thrown like real ones, so 3 and 4 are common and 25 is rare. The tests play full games between robots and check that neither side has an advantage.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `logic.js` and the screen is in `app.js`.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.

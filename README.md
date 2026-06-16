# Chess

A self-contained browser chess game with two-player hotseat and a simple computer opponent.

## How to Run

No build step or dependencies required.

1. Open `index.html` in any modern web browser (Chrome, Firefox, Safari, Edge).
2. Or serve locally:

```bash
# Python 3
python3 -m http.server 8000
# Then visit http://localhost:8000
```

## Features

- **Two Player (Hotseat)** — both players take turns on the same screen
- **vs Computer** — play against a minimax AI (depth 3); choose to play as White or Black
- Full rules: castling, en passant, pawn promotion, check/checkmate/stalemate
- Legal move highlighting, last-move highlight, king-in-check highlight
- Move list, captured pieces tray, undo, and new game

## Controls

- Click a piece to select it, then click a highlighted square to move
- When promoting a pawn, choose Queen, Rook, Bishop, or Knight
- **New Game** resets the board; **Undo** reverts the last move (or last two in vs Computer mode)

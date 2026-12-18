# Tic-tac-twist

Tic-tac-toe against the computer, with one big twist: **when the board fills up without a winner, it grows instead of ending in a draw.** Pick a mode, and you and the computer both play it.

**Play:** https://kun-zz.github.io/minigames/tic-tac-toe-twist/

## Why the board grows

With good play on a 3×3 board, tic-tac-toe is always a draw. So here a full board is not the end. It expands by one ring of empty cells on every side, your marks stay exactly where they were in the middle, and the game carries on with a harder target. Draws only happen on the biggest board.

## Quick start

1. Choose a mode (Classic, Bomb, Virus or Bolt) and press **Start game**.
2. Click or tap a cell to place your mark. The computer replies after a short pause.
3. Get the required number of marks in a row before the computer does.

## The rules (every mode)

### The goal

Make a straight line of your marks, horizontally, vertically or diagonally. How long the line must be depends on the board size:

| Board | Marks in a row to win |
|---|---|
| 3×3 (start) | 3 |
| 5×5 | 4 |
| 7×7 | 5 |

### Growing

- If every cell is full and nobody has won, the board grows by one cell on every side: 3×3 becomes 5×5, and 5×5 becomes 7×7.
- Every mark stays in place, in the centre of the new board.
- The target goes up by one at the same time, so a line of 3 that was almost a win on the small board now needs a 4th mark.
- The turn passes to the other side as normal, now on the bigger board. The game says "Board full, so it grew!" and shows the new target.
- If the 7×7 board fills up with no winner, the game is a **draw**.

### Who goes first

You and the computer take turns going first. In your first game you start, in the next one the computer starts, and so on. The status line tells you who goes first. This carries on when you press **New game** or **Change mode**, and starts over if you reload the page.

## The modes

### Classic

Plain tic-tac-toe with just the growing board. You play **X** and the computer plays **O**. There are no powers.

### Bomb 💣

Each side gets **one Bomb per game**.

- Press **Arm Bomb power**, then place a piece. The button shows that it's armed. Press it again to cancel before you place.
- When you place the armed piece, it **erases every enemy mark touching it**, including diagonals. That's up to 8 cells.
- Your own marks are never erased, and the piece you place stays.
- Use it to break up a line the computer is building, or to clear space around a spot you want.

### Virus 🦠

Each side gets **one Virus per game**.

- Press **Arm Virus power**, then place a piece.
- It **turns every enemy mark directly next to it into your mark**. That means up, down, left and right only, not diagonals.
- Converted marks count as yours straight away, so a Virus can finish a winning line in one move.

### Bolt ⚡

Each side gets **one Bolt per game**.

- Press **Arm Bolt power**, then place a piece. You then **move again straight away**.
- The second move is a normal move. If your first move wins, the game ends right there.
- If your first move fills the board and it grows, you still take your extra move on the bigger board.
- A Bolt is best for making two threats at once, so the computer can only block one.

### Rules for all powers

- A power can only be used on your own turn, and you must arm it before you place your piece.
- A power doesn't need to be used. An unused one simply sits there until the game ends.
- Powers don't carry over to the next game, and every new game gives each side a fresh one.
- The computer's power shows as ready or used under the board.
- In the three power modes, both sides' marks use the same emoji. Your marks are blue and the computer's are orange.

## The computer (medium difficulty)

The computer plays at a medium level, so it can be beaten:

- It **always takes a winning move** if it has one.
- Otherwise, it looks at every move, and in the power modes it also tries every move with its power, and scores the resulting board. Lines it can still complete count for it, and your open lines count against it, so it builds its own lines and blocks yours.
- It uses its power only when the result is clearly worth it, so it tends to save it for a good moment.
- It slightly prefers the middle, and breaks ties at random so it doesn't play the same way every game.
- About **1 turn in 5** it gets careless and stops looking at your lines that turn. It will still take a win, but it may miss a block.

## Tips

- On a 3×3 board the centre is the strongest start.
- In Bomb, hold your power until the computer has built a line, then wipe it out.
- In Virus, a piece placed next to several of the computer's marks can swing the whole board.
- In Bolt, look for a first move that builds a line, so your second move can complete a double threat.
- Remember the board will grow. A full 3×3 is not a draw, so think about lines that could still work with one more mark.

## Controls

| Control | What it does |
|---|---|
| Click or tap a cell | Place your mark |
| Arm power | Gets your power ready for your next piece (power modes only) |
| New game | Restarts in the same mode, with the other side going first |
| Change mode | Goes back to the mode picker |
| Sound: on/off | Turns the win, lose and draw sounds on or off |

## Changing things

Near the top of the script:

- `MISTAKE_CHANCE` (0.2) is how often the computer gets careless. Set it to `0` for a much tougher opponent.
- `POWER_COST` (120) is how reluctant the computer is to spend its power. A higher number makes it save it longer.
- `MAX_SIZE` (7) is the biggest board before a full board becomes a draw.
- `MODES` is the list of modes. A new power is added by giving it an entry there and a rule in the `applyMove` function.

The sounds are made in the browser, so there are no audio files. The sound setting is saved in the browser under `tttSound`.

© Kunal Kumar Jain

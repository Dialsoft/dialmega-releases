
> The tile puzzle by Sirius Software, 1992 to 1998, rebuilt for The Major
> BBS v10

The game
- Twenty-four tiles and a blank in a five by five frame. Put them in order
  with the arrow keys, 8 2 4 6, or U D L R.
- The board, the status and the goal are on one screen. Tiles in their
  right place turn green.
- High scores: games won, fewest moves and average moves of the best 18
  players.
- The board is saved when a caller leaves or hangs up, and waits.
- Pages from other callers appear in a box below the board.

What works differently from the original
- Every board can be solved. In the original, half of all boards could
  not, and nobody was told.
- A new board never starts with more than five tiles in place (a setting).
- Only what changes is sent, so it plays well on slow lines.
- Scores can grow past 32,767. The original went below zero after 328
  games.

For the sysop
- 12 settings on a screen inside the game (1 on the main menu). Changes
  work at once.
- No activation code, no trial period.

Safety
- Every setting and every loaded record is range-checked. A damaged board
  is replaced by a new one.
- A DIALMEGA.MSG from another version turns the game off with an audit
  trail note instead of stopping the BBS.

Good to know
- Scores of the 1990s version can't be carried over; everybody starts new.

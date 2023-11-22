Welcome to the chess wiki!

Example Game, with alpha beta pruning but no move ordering, 5 ply.

```
Nodes searched: 4276497, evaluation is -25
move 1: white moves knight from b1 to c3 (Nb1c3 - elapsed: 21.678043s)
 ♜ ♞ ♝ ♛ ♚ ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ ♟︎ ♟︎ ♟︎ ♟︎ ♟︎
 . . . . . . . .
 . . . . . . . .
 . . . . . . . .
 . . ♘ . . . . .
 ♙ ♙ ♙ ♙ ♙ ♙ ♙ ♙
 ♖ . ♗ ♕ ♔ ♗ ♘ ♖


Nodes searched: 6267684, evaluation is 200
move 1: black moves pawn from f7 to f6 (f7f6 - elapsed: 23.484056s)
 ♜ ♞ ♝ ♛ ♚ ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ ♟︎ ♟︎ . ♟︎ ♟︎
 . . . . . ♟︎ . .
 . . . . . . . .
 . . . . . . . .
 . . ♘ . . . . .
 ♙ ♙ ♙ ♙ ♙ ♙ ♙ ♙
 ♖ . ♗ ♕ ♔ ♗ ♘ ♖


Nodes searched: 1830646, evaluation is 45
move 2: white moves pawn from e2 to e3 (e2e3 - elapsed: 14.715801s)
 ♜ ♞ ♝ ♛ ♚ ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ ♟︎ ♟︎ . ♟︎ ♟︎
 . . . . . ♟︎ . .
 . . . . . . . .
 . . . . . . . .
 . . ♘ . ♙ . . .
 ♙ ♙ ♙ ♙ . ♙ ♙ ♙
 ♖ . ♗ ♕ ♔ ♗ ♘ ♖


Nodes searched: 9925368, evaluation is 235
move 2: black moves pawn from d7 to d6 (d7d6 - elapsed: 34.732258s)
 ♜ ♞ ♝ ♛ ♚ ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . ♟︎ . ♟︎ ♟︎
 . . . ♟︎ . ♟︎ . .
 . . . . . . . .
 . . . . . . . .
 . . ♘ . ♙ . . .
 ♙ ♙ ♙ ♙ . ♙ ♙ ♙
 ♖ . ♗ ♕ ♔ ♗ ♘ ♖


Nodes searched: 3132066, evaluation is 75
move 3: white moves bishop from f1 to c4 (Bf1c4 - elapsed: 32.293110s)
 ♜ ♞ ♝ ♛ ♚ ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . ♟︎ . ♟︎ ♟︎
 . . . ♟︎ . ♟︎ . .
 . . . . . . . .
 . . ♗ . . . . .
 . . ♘ . ♙ . . .
 ♙ ♙ ♙ ♙ . ♙ ♙ ♙
 ♖ . ♗ ♕ ♔ . ♘ ♖


Nodes searched: 42137791, evaluation is 250
move 3: black moves pawn from g7 to g6 (g7g6 - elapsed: 147.733398s)
 ♜ ♞ ♝ ♛ ♚ ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . ♟︎ . . ♟︎
 . . . ♟︎ . ♟︎ ♟︎ .
 . . . . . . . .
 . . ♗ . . . . .
 . . ♘ . ♙ . . .
 ♙ ♙ ♙ ♙ . ♙ ♙ ♙
 ♖ . ♗ ♕ ♔ . ♘ ♖


Nodes searched: 6108388, evaluation is 85
move 4: white moves knight from g1 to f3 (Ng1f3 - elapsed: 41.198490s)
 ♜ ♞ ♝ ♛ ♚ ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . ♟︎ . . ♟︎
 . . . ♟︎ . ♟︎ ♟︎ .
 . . . . . . . .
 . . ♗ . . . . .
 . . ♘ . ♙ ♘ . .
 ♙ ♙ ♙ ♙ . ♙ ♙ ♙
 ♖ . ♗ ♕ ♔ . . ♖


Nodes searched: 50893366, evaluation is 250
move 4: black moves knight from b8 to c6 (Nb8c6 - elapsed: 190.706497s)
 ♜ . ♝ ♛ ♚ ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . ♟︎ . . ♟︎
 . . ♞ ♟︎ . ♟︎ ♟︎ .
 . . . . . . . .
 . . ♗ . . . . .
 . . ♘ . ♙ ♘ . .
 ♙ ♙ ♙ ♙ . ♙ ♙ ♙
 ♖ . ♗ ♕ ♔ . . ♖


Nodes searched: 30912770, evaluation is 60
move 5: white moves queen from d1 to e2 (Qd1e2 - elapsed: 150.092209s)
 ♜ . ♝ ♛ ♚ ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . ♟︎ . . ♟︎
 . . ♞ ♟︎ . ♟︎ ♟︎ .
 . . . . . . . .
 . . ♗ . . . . .
 . . ♘ . ♙ ♘ . .
 ♙ ♙ ♙ ♙ ♕ ♙ ♙ ♙
 ♖ . ♗ . ♔ . . ♖


Nodes searched: 73111514, evaluation is 235
move 5: black moves knight from c6 to e5 (Nc6e5 - elapsed: 284.914551s)
 ♜ . ♝ ♛ ♚ ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . ♟︎ . . ♟︎
 . . . ♟︎ . ♟︎ ♟︎ .
 . . . . ♞ . . .
 . . ♗ . . . . .
 . . ♘ . ♙ ♘ . .
 ♙ ♙ ♙ ♙ ♕ ♙ ♙ ♙
 ♖ . ♗ . ♔ . . ♖


Nodes searched: 42942001, evaluation is 80
move 6: white moves bishop from c4 to b5 (Bc4b5 - elapsed: 205.378967s)
 ♜ . ♝ ♛ ♚ ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . ♟︎ . . ♟︎
 . . . ♟︎ . ♟︎ ♟︎ .
 . ♗ . . ♞ . . .
 . . . . . . . .
 . . ♘ . ♙ ♘ . .
 ♙ ♙ ♙ ♙ ♕ ♙ ♙ ♙
 ♖ . ♗ . ♔ . . ♖


Nodes searched: 16098674, evaluation is 230
move 6: black moves king from e8 to f7 (Ke8f7 - elapsed: 65.668877s)
 ♜ . ♝ ♛ . ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . ♟︎ ♚ . ♟︎
 . . . ♟︎ . ♟︎ ♟︎ .
 . ♗ . . ♞ . . .
 . . . . . . . .
 . . ♘ . ♙ ♘ . .
 ♙ ♙ ♙ ♙ ♕ ♙ ♙ ♙
 ♖ . ♗ . ♔ . . ♖


Nodes searched: 32644060, evaluation is 60
move 7: white moves knight from f3 to e5 capturing black knight at e5 (Nf3xe5 - elapsed: 148.901306s)
 ♜ . ♝ ♛ . ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . ♟︎ ♚ . ♟︎
 . . . ♟︎ . ♟︎ ♟︎ .
 . ♗ . . ♘ . . .
 . . . . . . . .
 . . ♘ . ♙ . . .
 ♙ ♙ ♙ ♙ ♕ ♙ ♙ ♙
 ♖ . ♗ . ♔ . . ♖


Nodes searched: 3580936, evaluation is 230
move 7: black moves pawn from d6 to e5 capturing white knight at e5 (d6xe5 - elapsed: 18.718187s)
 ♜ . ♝ ♛ . ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . ♟︎ ♚ . ♟︎
 . . . . . ♟︎ ♟︎ .
 . ♗ . . ♟︎ . . .
 . . . . . . . .
 . . ♘ . ♙ . . .
 ♙ ♙ ♙ ♙ ♕ ♙ ♙ ♙
 ♖ . ♗ . ♔ . . ♖


Nodes searched: 26148105, evaluation is 65
move 8: white moves bishop from b5 to c4 (Bb5c4 - elapsed: 128.923370s)
 ♜ . ♝ ♛ . ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . ♟︎ ♚ . ♟︎
 . . . . . ♟︎ ♟︎ .
 . . . . ♟︎ . . .
 . . ♗ . . . . .
 . . ♘ . ♙ . . .
 ♙ ♙ ♙ ♙ ♕ ♙ ♙ ♙
 ♖ . ♗ . ♔ . . ♖


Nodes searched: 11679459, evaluation is 235
move 8: black moves king from f7 to g7 (Kf7g7 - elapsed: 40.799263s)
 ♜ . ♝ ♛ . ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . ♟︎ . ♚ ♟︎
 . . . . . ♟︎ ♟︎ .
 . . . . ♟︎ . . .
 . . ♗ . . . . .
 . . ♘ . ♙ . . .
 ♙ ♙ ♙ ♙ ♕ ♙ ♙ ♙
 ♖ . ♗ . ♔ . . ♖


Nodes searched: 17055354, evaluation is 50
move 9: white moves pawn from e3 to e4 (e3e4 - elapsed: 102.988106s)
 ♜ . ♝ ♛ . ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . ♟︎ . ♚ ♟︎
 . . . . . ♟︎ ♟︎ .
 . . . . ♟︎ . . .
 . . ♗ . ♙ . . .
 . . ♘ . . . . .
 ♙ ♙ ♙ ♙ ♕ ♙ ♙ ♙
 ♖ . ♗ . ♔ . . ♖


Nodes searched: 34542073, evaluation is 220
move 9: black moves pawn from e7 to e6 (e7e6 - elapsed: 122.847969s)
 ♜ . ♝ ♛ . ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ ♟︎ ♟︎ .
 . . . . ♟︎ . . .
 . . ♗ . ♙ . . .
 . . ♘ . . . . .
 ♙ ♙ ♙ ♙ ♕ ♙ ♙ ♙
 ♖ . ♗ . ♔ . . ♖


Nodes searched: 22098589, evaluation is -75
move 10: white moves queen from e2 to e3 (Qe2e3 - elapsed: 90.541817s)
 ♜ . ♝ ♛ . ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ ♟︎ ♟︎ .
 . . . . ♟︎ . . .
 . . ♗ . ♙ . . .
 . . ♘ . ♕ . . .
 ♙ ♙ ♙ ♙ . ♙ ♙ ♙
 ♖ . ♗ . ♔ . . ♖


Nodes searched: 60014319, evaluation is 220
move 10: black moves bishop from c8 to d7 (Bc8d7 - elapsed: 219.531647s)
 ♜ . . ♛ . ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ ♝ . . ♚ ♟︎
 . . . . ♟︎ ♟︎ ♟︎ .
 . . . . ♟︎ . . .
 . . ♗ . ♙ . . .
 . . ♘ . ♕ . . .
 ♙ ♙ ♙ ♙ . ♙ ♙ ♙
 ♖ . ♗ . ♔ . . ♖

```

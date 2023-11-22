Welcome to the chess wiki!

Example Game with alpha beta pruning and move ordering, 6 ply.

https://lichess.org/12HzHVx9

```
...

Nodes searched: 16647265, evaluation is 50
move 9: white moves pawn from e3 to e4 (e3e4 - elapsed: 86.186813s)
 ♜ . ♝ ♛ . ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . ♟︎ . ♚ ♟︎
 . . . . . ♟︎ ♟︎ .
 . . . . ♟︎ . . .
 . . ♗ . ♙ . . .
 . . ♘ . . . . .
 ♙ ♙ ♙ ♙ ♕ ♙ ♙ ♙
 ♖ . ♗ . ♔ . . ♖


Nodes searched: 18048937, evaluation is 220
move 9: black moves pawn from e7 to e6 (e7e6 - elapsed: 63.227684s)
 ♜ . ♝ ♛ . ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ ♟︎ ♟︎ .
 . . . . ♟︎ . . .
 . . ♗ . ♙ . . .
 . . ♘ . . . . .
 ♙ ♙ ♙ ♙ ♕ ♙ ♙ ♙
 ♖ . ♗ . ♔ . . ♖


Nodes searched: 16749194, evaluation is -75
move 10: white moves queen from e2 to e3 (Qe2e3 - elapsed: 69.411385s)
 ♜ . ♝ ♛ . ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ ♟︎ ♟︎ .
 . . . . ♟︎ . . .
 . . ♗ . ♙ . . .
 . . ♘ . ♕ . . .
 ♙ ♙ ♙ ♙ . ♙ ♙ ♙
 ♖ . ♗ . ♔ . . ♖


Nodes searched: 28645570, evaluation is 220
move 10: black moves bishop from c8 to d7 (Bc8d7 - elapsed: 98.642792s)
 ♜ . . ♛ . ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ ♝ . . ♚ ♟︎
 . . . . ♟︎ ♟︎ ♟︎ .
 . . . . ♟︎ . . .
 . . ♗ . ♙ . . .
 . . ♘ . ♕ . . .
 ♙ ♙ ♙ ♙ . ♙ ♙ ♙
 ♖ . ♗ . ♔ . . ♖


Nodes searched: 38545808, evaluation is -70
move 11: white moves king from e1 to d1 (Ke1d1 - elapsed: 167.855225s)
 ♜ . . ♛ . ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ ♝ . . ♚ ♟︎
 . . . . ♟︎ ♟︎ ♟︎ .
 . . . . ♟︎ . . .
 . . ♗ . ♙ . . .
 . . ♘ . ♕ . . .
 ♙ ♙ ♙ ♙ . ♙ ♙ ♙
 ♖ . ♗ ♔ . . . ♖


Nodes searched: 28736129, evaluation is 220
move 11: black moves queen from d8 to e7 (Qd8e7 - elapsed: 95.601463s)
 ♜ . . . . ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ ♝ ♛ . ♚ ♟︎
 . . . . ♟︎ ♟︎ ♟︎ .
 . . . . ♟︎ . . .
 . . ♗ . ♙ . . .
 . . ♘ . ♕ . . .
 ♙ ♙ ♙ ♙ . ♙ ♙ ♙
 ♖ . ♗ ♔ . . . ♖


Nodes searched: 73829883, evaluation is -60
move 12: white moves knight from c3 to b5 (Nc3b5 - elapsed: 324.279419s)
 ♜ . . . . ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ ♝ ♛ . ♚ ♟︎
 . . . . ♟︎ ♟︎ ♟︎ .
 . ♘ . . ♟︎ . . .
 . . ♗ . ♙ . . .
 . . . . ♕ . . .
 ♙ ♙ ♙ ♙ . ♙ ♙ ♙
 ♖ . ♗ ♔ . . . ♖


Nodes searched: 183540804, evaluation is 95
move 12: black moves bishop from d7 to b5 capturing white knight at b5 (Bd7xb5 - elapsed: 600.741516s)
 ♜ . . . . ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . ♛ . ♚ ♟︎
 . . . . ♟︎ ♟︎ ♟︎ .
 . ♝ . . ♟︎ . . .
 . . ♗ . ♙ . . .
 . . . . ♕ . . .
 ♙ ♙ ♙ ♙ . ♙ ♙ ♙
 ♖ . ♗ ♔ . . . ♖


Nodes searched: 47154292, evaluation is -65
move 13: white moves bishop from c4 to b5 capturing black bishop at b5 (Bc4xb5 - elapsed: 197.956635s)
 ♜ . . . . ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . ♛ . ♚ ♟︎
 . . . . ♟︎ ♟︎ ♟︎ .
 . ♗ . . ♟︎ . . .
 . . . . ♙ . . .
 . . . . ♕ . . .
 ♙ ♙ ♙ ♙ . ♙ ♙ ♙
 ♖ . ♗ ♔ . . . ♖


Nodes searched: 25139616, evaluation is 225
move 13: black moves queen from e7 to c5 (Qe7c5 - elapsed: 86.105576s)
 ♜ . . . . ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ ♟︎ ♟︎ .
 . ♗ ♛ . ♟︎ . . .
 . . . . ♙ . . .
 . . . . ♕ . . .
 ♙ ♙ ♙ ♙ . ♙ ♙ ♙
 ♖ . ♗ ♔ . . . ♖


Nodes searched: 29182086, evaluation is 45
move 14: white moves queen from e3 to c5 capturing black queen at c5 (Qe3xc5 - elapsed: 132.683594s)
 ♜ . . . . ♝ ♞ ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ ♟︎ ♟︎ .
 . ♗ ♕ . ♟︎ . . .
 . . . . ♙ . . .
 . . . . . . . .
 ♙ ♙ ♙ ♙ . ♙ ♙ ♙
 ♖ . ♗ ♔ . . . ♖


Nodes searched: 1096309, evaluation is 170
move 14: black moves bishop from f8 to c5 capturing white queen at c5 (Bf8xc5 - elapsed: 4.709435s)
 ♜ . . . . . ♞ ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ ♟︎ ♟︎ .
 . ♗ ♝ . ♟︎ . . .
 . . . . ♙ . . .
 . . . . . . . .
 ♙ ♙ ♙ ♙ . ♙ ♙ ♙
 ♖ . ♗ ♔ . . . ♖


Nodes searched: 7806215, evaluation is -65
move 15: white moves pawn from f2 to f4 (f2f4 - elapsed: 28.379295s)
 ♜ . . . . . ♞ ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ ♟︎ ♟︎ .
 . ♗ ♝ . ♟︎ . . .
 . . . . ♙ ♙ . .
 . . . . . . . .
 ♙ ♙ ♙ ♙ . . ♙ ♙
 ♖ . ♗ ♔ . . . ♖


Nodes searched: 15107853, evaluation is 85
move 15: black moves pawn from e5 to f4 capturing white pawn at f4 (e5xf4 - elapsed: 52.715073s)
 ♜ . . . . . ♞ ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ ♟︎ ♟︎ .
 . ♗ ♝ . . . . .
 . . . . ♙ ♟︎ . .
 . . . . . . . .
 ♙ ♙ ♙ ♙ . . ♙ ♙
 ♖ . ♗ ♔ . . . ♖


Nodes searched: 4376340, evaluation is -95
move 16: white moves rook from h1 to f1 (Rh1f1 - elapsed: 25.181019s)
 ♜ . . . . . ♞ ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ ♟︎ ♟︎ .
 . ♗ ♝ . . . . .
 . . . . ♙ ♟︎ . .
 . . . . . . . .
 ♙ ♙ ♙ ♙ . . ♙ ♙
 ♖ . ♗ ♔ . ♖ . .


Nodes searched: 20632414, evaluation is 85
move 16: black moves pawn from g6 to g5 (g6g5 - elapsed: 67.326515s)
 ♜ . . . . . ♞ ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ ♟︎ . .
 . ♗ ♝ . . . ♟︎ .
 . . . . ♙ ♟︎ . .
 . . . . . . . .
 ♙ ♙ ♙ ♙ . . ♙ ♙
 ♖ . ♗ ♔ . ♖ . .


Nodes searched: 10977489, evaluation is -105
move 17: white moves bishop from b5 to c4 (Bb5c4 - elapsed: 44.177704s)
 ♜ . . . . . ♞ ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ ♟︎ . .
 . . ♝ . . . ♟︎ .
 . . ♗ . ♙ ♟︎ . .
 . . . . . . . .
 ♙ ♙ ♙ ♙ . . ♙ ♙
 ♖ . ♗ ♔ . ♖ . .


Nodes searched: 14166775, evaluation is 75
move 17: black moves rook from a8 to e8 (Ra8e8 - elapsed: 46.077614s)
 . . . . ♜ . ♞ ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ ♟︎ . .
 . . ♝ . . . ♟︎ .
 . . ♗ . ♙ ♟︎ . .
 . . . . . . . .
 ♙ ♙ ♙ ♙ . . ♙ ♙
 ♖ . ♗ ♔ . ♖ . .


Nodes searched: 12395647, evaluation is -110
move 18: white moves rook from a1 to b1 (Ra1b1 - elapsed: 49.008526s)
 . . . . ♜ . ♞ ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ ♟︎ . .
 . . ♝ . . . ♟︎ .
 . . ♗ . ♙ ♟︎ . .
 . . . . . . . .
 ♙ ♙ ♙ ♙ . . ♙ ♙
 . ♖ ♗ ♔ . ♖ . .


Nodes searched: 16391732, evaluation is 75
move 18: black moves knight from g8 to h6 (Ng8h6 - elapsed: 53.356930s)
 . . . . ♜ . . ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ ♟︎ . ♞
 . . ♝ . . . ♟︎ .
 . . ♗ . ♙ ♟︎ . .
 . . . . . . . .
 ♙ ♙ ♙ ♙ . . ♙ ♙
 . ♖ ♗ ♔ . ♖ . .


Nodes searched: 20075086, evaluation is -120
move 19: white moves pawn from h2 to h4 (h2h4 - elapsed: 79.204506s)
 . . . . ♜ . . ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ ♟︎ . ♞
 . . ♝ . . . ♟︎ .
 . . ♗ . ♙ ♟︎ . ♙
 . . . . . . . .
 ♙ ♙ ♙ ♙ . . ♙ .
 . ♖ ♗ ♔ . ♖ . .


Nodes searched: 29976798, evaluation is 75
move 19: black moves bishop from c5 to f8 (Bc5f8 - elapsed: 110.022949s)
 . . . . ♜ ♝ . ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ ♟︎ . ♞
 . . . . . . ♟︎ .
 . . ♗ . ♙ ♟︎ . ♙
 . . . . . . . .
 ♙ ♙ ♙ ♙ . . ♙ .
 . ♖ ♗ ♔ . ♖ . .


Nodes searched: 5412811, evaluation is -90
move 20: white moves pawn from h4 to g5 capturing black pawn at g5 (h4xg5 - elapsed: 40.275024s)
 . . . . ♜ ♝ . ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ ♟︎ . ♞
 . . . . . . ♙ .
 . . ♗ . ♙ ♟︎ . .
 . . . . . . . .
 ♙ ♙ ♙ ♙ . . ♙ .
 . ♖ ♗ ♔ . ♖ . .


Nodes searched: 1348850, evaluation is 75
move 20: black moves pawn from f6 to g5 capturing white pawn at g5 (f6xg5 - elapsed: 4.550655s)
 . . . . ♜ ♝ . ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ . . ♞
 . . . . . . ♟︎ .
 . . ♗ . ♙ ♟︎ . .
 . . . . . . . .
 ♙ ♙ ♙ ♙ . . ♙ .
 . ♖ ♗ ♔ . ♖ . .


Nodes searched: 6927343, evaluation is -105
move 21: white moves rook from f1 to h1 (Rf1h1 - elapsed: 28.752628s)
 . . . . ♜ ♝ . ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ . . ♞
 . . . . . . ♟︎ .
 . . ♗ . ♙ ♟︎ . .
 . . . . . . . .
 ♙ ♙ ♙ ♙ . . ♙ .
 . ♖ ♗ ♔ . . . ♖


Nodes searched: 13955245, evaluation is 75
move 21: black moves knight from h6 to g4 (Nh6g4 - elapsed: 40.865211s)
 . . . . ♜ ♝ . ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ . . .
 . . . . . . ♟︎ .
 . . ♗ . ♙ ♟︎ ♞ .
 . . . . . . . .
 ♙ ♙ ♙ ♙ . . ♙ .
 . ♖ ♗ ♔ . . . ♖


Nodes searched: 18627056, evaluation is -160
move 22: white moves king from d1 to e2 (Kd1e2 - elapsed: 60.577724s)
 . . . . ♜ ♝ . ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ . . .
 . . . . . . ♟︎ .
 . . ♗ . ♙ ♟︎ ♞ .
 . . . . . . . .
 ♙ ♙ ♙ ♙ ♔ . ♙ .
 . ♖ ♗ . . . . ♖


Nodes searched: 15409227, evaluation is 65
move 22: black moves knight from g4 to e5 (Ng4e5 - elapsed: 49.403191s)
 . . . . ♜ ♝ . ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ . . .
 . . . . ♞ . ♟︎ .
 . . ♗ . ♙ ♟︎ . .
 . . . . . . . .
 ♙ ♙ ♙ ♙ ♔ . ♙ .
 . ♖ ♗ . . . . ♖


Nodes searched: 4533922, evaluation is -135
move 23: white moves bishop from c4 to b3 (Bc4b3 - elapsed: 15.586952s)
 . . . . ♜ ♝ . ♜
 ♟︎ ♟︎ ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ . . .
 . . . . ♞ . ♟︎ .
 . . . . ♙ ♟︎ . .
 . ♗ . . . . . .
 ♙ ♙ ♙ ♙ ♔ . ♙ .
 . ♖ ♗ . . . . ♖


Nodes searched: 24408745, evaluation is 70
move 23: black moves pawn from b7 to b5 (b7b5 - elapsed: 78.669312s)
 . . . . ♜ ♝ . ♜
 ♟︎ . ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ . . .
 . ♟︎ . . ♞ . ♟︎ .
 . . . . ♙ ♟︎ . .
 . ♗ . . . . . .
 ♙ ♙ ♙ ♙ ♔ . ♙ .
 . ♖ ♗ . . . . ♖


Nodes searched: 19681760, evaluation is -130
move 24: white moves rook from h1 to h2 (Rh1h2 - elapsed: 62.491901s)
 . . . . ♜ ♝ . ♜
 ♟︎ . ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ . . .
 . ♟︎ . . ♞ . ♟︎ .
 . . . . ♙ ♟︎ . .
 . ♗ . . . . . .
 ♙ ♙ ♙ ♙ ♔ . ♙ ♖
 . ♖ ♗ . . . . .


Nodes searched: 16620675, evaluation is 35
move 24: black moves knight from e5 to c6 (Ne5c6 - elapsed: 55.653210s)
 . . . . ♜ ♝ . ♜
 ♟︎ . ♟︎ . . . ♚ ♟︎
 . . ♞ . ♟︎ . . .
 . ♟︎ . . . . ♟︎ .
 . . . . ♙ ♟︎ . .
 . ♗ . . . . . .
 ♙ ♙ ♙ ♙ ♔ . ♙ ♖
 . ♖ ♗ . . . . .


Nodes searched: 7392832, evaluation is -200
move 25: white moves pawn from c2 to c3 (c2c3 - elapsed: 24.855354s)
 . . . . ♜ ♝ . ♜
 ♟︎ . ♟︎ . . . ♚ ♟︎
 . . ♞ . ♟︎ . . .
 . ♟︎ . . . . ♟︎ .
 . . . . ♙ ♟︎ . .
 . ♗ ♙ . . . . .
 ♙ ♙ . ♙ ♔ . ♙ ♖
 . ♖ ♗ . . . . .


Nodes searched: 15620132, evaluation is 35
move 25: black moves knight from c6 to d8 (Nc6d8 - elapsed: 50.396996s)
 . . . ♞ ♜ ♝ . ♜
 ♟︎ . ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ . . .
 . ♟︎ . . . . ♟︎ .
 . . . . ♙ ♟︎ . .
 . ♗ ♙ . . . . .
 ♙ ♙ . ♙ ♔ . ♙ ♖
 . ♖ ♗ . . . . .


Nodes searched: 4875983, evaluation is -120
move 26: white moves king from e2 to f3 (Ke2f3 - elapsed: 25.743488s)
 . . . ♞ ♜ ♝ . ♜
 ♟︎ . ♟︎ . . . ♚ ♟︎
 . . . . ♟︎ . . .
 . ♟︎ . . . . ♟︎ .
 . . . . ♙ ♟︎ . .
 . ♗ ♙ . . ♔ . .
 ♙ ♙ . ♙ . . ♙ ♖
 . ♖ ♗ . . . . .


Nodes searched: 5584321, evaluation is 30
move 26: black moves king from g7 to f6 (Kg7f6 - elapsed: 18.019114s)
 . . . ♞ ♜ ♝ . ♜
 ♟︎ . ♟︎ . . . . ♟︎
 . . . . ♟︎ ♚ . .
 . ♟︎ . . . . ♟︎ .
 . . . . ♙ ♟︎ . .
 . ♗ ♙ . . ♔ . .
 ♙ ♙ . ♙ . . ♙ ♖
 . ♖ ♗ . . . . .


Nodes searched: 3140917, evaluation is -140
move 27: white moves pawn from d2 to d3 (d2d3 - elapsed: 18.889418s)
 . . . ♞ ♜ ♝ . ♜
 ♟︎ . ♟︎ . . . . ♟︎
 . . . . ♟︎ ♚ . .
 . ♟︎ . . . . ♟︎ .
 . . . . ♙ ♟︎ . .
 . ♗ ♙ ♙ . ♔ . .
 ♙ ♙ . . . . ♙ ♖
 . ♖ ♗ . . . . .


Nodes searched: 8369541, evaluation is 25
move 27: black moves pawn from a7 to a5 (a7a5 - elapsed: 25.199654s)
 . . . ♞ ♜ ♝ . ♜
 . . ♟︎ . . . . ♟︎
 . . . . ♟︎ ♚ . .
 ♟︎ ♟︎ . . . . ♟︎ .
 . . . . ♙ ♟︎ . .
 . ♗ ♙ ♙ . ♔ . .
 ♙ ♙ . . . . ♙ ♖
 . ♖ ♗ . . . . .


Nodes searched: 3075528, evaluation is -140
move 28: white moves bishop from b3 to c2 (Bb3c2 - elapsed: 20.112841s)
 . . . ♞ ♜ ♝ . ♜
 . . ♟︎ . . . . ♟︎
 . . . . ♟︎ ♚ . .
 ♟︎ ♟︎ . . . . ♟︎ .
 . . . . ♙ ♟︎ . .
 . . ♙ ♙ . ♔ . .
 ♙ ♙ ♗ . . . ♙ ♖
 . ♖ ♗ . . . . .


Nodes searched: 8884601, evaluation is 10
move 28: black moves pawn from b5 to b4 (b5b4 - elapsed: 26.750917s)
 . . . ♞ ♜ ♝ . ♜
 . . ♟︎ . . . . ♟︎
 . . . . ♟︎ ♚ . .
 ♟︎ . . . . . ♟︎ .
 . ♟︎ . . ♙ ♟︎ . .
 . . ♙ ♙ . ♔ . .
 ♙ ♙ ♗ . . . ♙ ♖
 . ♖ ♗ . . . . .


Nodes searched: 4854426, evaluation is -140
move 29: white moves bishop from c1 to d2 (Bc1d2 - elapsed: 21.936697s)
 . . . ♞ ♜ ♝ . ♜
 . . ♟︎ . . . . ♟︎
 . . . . ♟︎ ♚ . .
 ♟︎ . . . . . ♟︎ .
 . ♟︎ . . ♙ ♟︎ . .
 . . ♙ ♙ . ♔ . .
 ♙ ♙ ♗ ♗ . . ♙ ♖
 . ♖ . . . . . .


Nodes searched: 22774373, evaluation is 10
move 29: black moves king from f6 to g6 (Kf6g6 - elapsed: 64.896309s)
 . . . ♞ ♜ ♝ . ♜
 . . ♟︎ . . . . ♟︎
 . . . . ♟︎ . ♚ .
 ♟︎ . . . . . ♟︎ .
 . ♟︎ . . ♙ ♟︎ . .
 . . ♙ ♙ . ♔ . .
 ♙ ♙ ♗ ♗ . . ♙ ♖
 . ♖ . . . . . .


Nodes searched: 6010793, evaluation is -100
move 30: white moves bishop from c2 to a4 (Bc2a4 - elapsed: 29.370132s)
 . . . ♞ ♜ ♝ . ♜
 . . ♟︎ . . . . ♟︎
 . . . . ♟︎ . ♚ .
 ♟︎ . . . . . ♟︎ .
 ♗ ♟︎ . . ♙ ♟︎ . .
 . . ♙ ♙ . ♔ . .
 ♙ ♙ . ♗ . . ♙ ♖
 . ♖ . . . . . .


Nodes searched: 4438248, evaluation is 70
move 30: black moves pawn from c7 to c6 (c7c6 - elapsed: 12.832937s)
 . . . ♞ ♜ ♝ . ♜
 . . . . . . . ♟︎
 . . ♟︎ . ♟︎ . ♚ .
 ♟︎ . . . . . ♟︎ .
 ♗ ♟︎ . . ♙ ♟︎ . .
 . . ♙ ♙ . ♔ . .
 ♙ ♙ . ♗ . . ♙ ♖
 . ♖ . . . . . .


Nodes searched: 3416113, evaluation is -110
move 31: white moves pawn from c3 to b4 capturing black pawn at b4 (c3xb4 - elapsed: 19.132429s)
 . . . ♞ ♜ ♝ . ♜
 . . . . . . . ♟︎
 . . ♟︎ . ♟︎ . ♚ .
 ♟︎ . . . . . ♟︎ .
 ♗ ♙ . . ♙ ♟︎ . .
 . . . ♙ . ♔ . .
 ♙ ♙ . ♗ . . ♙ ♖
 . ♖ . . . . . .


Nodes searched: 16265970, evaluation is 50
move 31: black moves bishop from f8 to b4 capturing white pawn at b4 (Bf8xb4 - elapsed: 47.029198s)
 . . . ♞ ♜ . . ♜
 . . . . . . . ♟︎
 . . ♟︎ . ♟︎ . ♚ .
 ♟︎ . . . . . ♟︎ .
 ♗ ♝ . . ♙ ♟︎ . .
 . . . ♙ . ♔ . .
 ♙ ♙ . ♗ . . ♙ ♖
 . ♖ . . . . . .


Nodes searched: 4425806, evaluation is -85
move 32: white moves bishop from d2 to b4 capturing black bishop at b4 (Bd2xb4 - elapsed: 21.437527s)
 . . . ♞ ♜ . . ♜
 . . . . . . . ♟︎
 . . ♟︎ . ♟︎ . ♚ .
 ♟︎ . . . . . ♟︎ .
 ♗ ♗ . . ♙ ♟︎ . .
 . . . ♙ . ♔ . .
 ♙ ♙ . . . . ♙ ♖
 . ♖ . . . . . .


Nodes searched: 427562, evaluation is 55
move 32: black moves pawn from a5 to b4 capturing white bishop at b4 (a5xb4 - elapsed: 1.541155s)
 . . . ♞ ♜ . . ♜
 . . . . . . . ♟︎
 . . ♟︎ . ♟︎ . ♚ .
 . . . . . . ♟︎ .
 ♗ ♟︎ . . ♙ ♟︎ . .
 . . . ♙ . ♔ . .
 ♙ ♙ . . . . ♙ ♖
 . ♖ . . . . . .


Nodes searched: 1253022, evaluation is -90
move 33: white moves pawn from g2 to g3 (g2g3 - elapsed: 8.539596s)
 . . . ♞ ♜ . . ♜
 . . . . . . . ♟︎
 . . ♟︎ . ♟︎ . ♚ .
 . . . . . . ♟︎ .
 ♗ ♟︎ . . ♙ ♟︎ . .
 . . . ♙ . ♔ ♙ .
 ♙ ♙ . . . . . ♖
 . ♖ . . . . . .


Nodes searched: 5464393, evaluation is 40
move 33: black moves rook from h8 to g8 (Rh8g8 - elapsed: 15.572162s)
 . . . ♞ ♜ . ♜ .
 . . . . . . . ♟︎
 . . ♟︎ . ♟︎ . ♚ .
 . . . . . . ♟︎ .
 ♗ ♟︎ . . ♙ ♟︎ . .
 . . . ♙ . ♔ ♙ .
 ♙ ♙ . . . . . ♖
 . ♖ . . . . . .


Nodes searched: 970215, evaluation is -85
move 34: white moves rook from h2 to g2 (Rh2g2 - elapsed: 7.979022s)
 . . . ♞ ♜ . ♜ .
 . . . . . . . ♟︎
 . . ♟︎ . ♟︎ . ♚ .
 . . . . . . ♟︎ .
 ♗ ♟︎ . . ♙ ♟︎ . .
 . . . ♙ . ♔ ♙ .
 ♙ ♙ . . . . ♖ .
 . ♖ . . . . . .


Nodes searched: 3349932, evaluation is 45
move 34: black moves rook from e8 to f8 (Re8f8 - elapsed: 10.585408s)
 . . . ♞ . ♜ ♜ .
 . . . . . . . ♟︎
 . . ♟︎ . ♟︎ . ♚ .
 . . . . . . ♟︎ .
 ♗ ♟︎ . . ♙ ♟︎ . .
 . . . ♙ . ♔ ♙ .
 ♙ ♙ . . . . ♖ .
 . ♖ . . . . . .


Nodes searched: 1389214, evaluation is -120
move 35: white moves bishop from a4 to b3 (Ba4b3 - elapsed: 7.996319s)
 . . . ♞ . ♜ ♜ .
 . . . . . . . ♟︎
 . . ♟︎ . ♟︎ . ♚ .
 . . . . . . ♟︎ .
 . ♟︎ . . ♙ ♟︎ . .
 . ♗ . ♙ . ♔ ♙ .
 ♙ ♙ . . . . ♖ .
 . ♖ . . . . . .


Nodes searched: 2854468, evaluation is 60
move 35: black moves pawn from c6 to c5 (c6c5 - elapsed: 9.254026s)
 . . . ♞ . ♜ ♜ .
 . . . . . . . ♟︎
 . . . . ♟︎ . ♚ .
 . . ♟︎ . . . ♟︎ .
 . ♟︎ . . ♙ ♟︎ . .
 . ♗ . ♙ . ♔ ♙ .
 ♙ ♙ . . . . ♖ .
 . ♖ . . . . . .


Nodes searched: 1607350, evaluation is -120
move 36: white moves king from f3 to f2 (Kf3f2 - elapsed: 8.709584s)
 . . . ♞ . ♜ ♜ .
 . . . . . . . ♟︎
 . . . . ♟︎ . ♚ .
 . . ♟︎ . . . ♟︎ .
 . ♟︎ . . ♙ ♟︎ . .
 . ♗ . ♙ . . ♙ .
 ♙ ♙ . . . ♔ ♖ .
 . ♖ . . . . . .


Nodes searched: 3666676, evaluation is 25
move 36: black moves pawn from c5 to c4 (c5c4 - elapsed: 12.668502s)
 . . . ♞ . ♜ ♜ .
 . . . . . . . ♟︎
 . . . . ♟︎ . ♚ .
 . . . . . . ♟︎ .
 . ♟︎ ♟︎ . ♙ ♟︎ . .
 . ♗ . ♙ . . ♙ .
 ♙ ♙ . . . ♔ ♖ .
 . ♖ . . . . . .


Nodes searched: 317656, evaluation is -95
move 37: white moves bishop from b3 to c4 capturing black pawn at c4 (Bb3xc4 - elapsed: 1.992809s)
 . . . ♞ . ♜ ♜ .
 . . . . . . . ♟︎
 . . . . ♟︎ . ♚ .
 . . . . . . ♟︎ .
 . ♟︎ ♗ . ♙ ♟︎ . .
 . . . ♙ . . ♙ .
 ♙ ♙ . . . ♔ ♖ .
 . ♖ . . . . . .


Nodes searched: 3453118, evaluation is 125
move 37: black moves pawn from b4 to b3 (b4b3 - elapsed: 11.972744s)
 . . . ♞ . ♜ ♜ .
 . . . . . . . ♟︎
 . . . . ♟︎ . ♚ .
 . . . . . . ♟︎ .
 . . ♗ . ♙ ♟︎ . .
 . ♟︎ . ♙ . . ♙ .
 ♙ ♙ . . . ♔ ♖ .
 . ♖ . . . . . .


Nodes searched: 1705927, evaluation is 75
move 38: white moves bishop from c4 to b3 capturing black pawn at b3 (Bc4xb3 - elapsed: 7.947662s)
 . . . ♞ . ♜ ♜ .
 . . . . . . . ♟︎
 . . . . ♟︎ . ♚ .
 . . . . . . ♟︎ .
 . . . . ♙ ♟︎ . .
 . ♗ . ♙ . . ♙ .
 ♙ ♙ . . . ♔ ♖ .
 . ♖ . . . . . .


Nodes searched: 3397852, evaluation is 260
move 38: black moves rook from g8 to g7 (Rg8g7 - elapsed: 10.310872s)
 . . . ♞ . ♜ . .
 . . . . . . ♜ ♟︎
 . . . . ♟︎ . ♚ .
 . . . . . . ♟︎ .
 . . . . ♙ ♟︎ . .
 . ♗ . ♙ . . ♙ .
 ♙ ♙ . . . ♔ ♖ .
 . ♖ . . . . . .


Nodes searched: 5392116, evaluation is -15
move 39: white moves pawn from g3 to f4 capturing black pawn at f4 (g3xf4 - elapsed: 18.945871s)
 . . . ♞ . ♜ . .
 . . . . . . ♜ ♟︎
 . . . . ♟︎ . ♚ .
 . . . . . . ♟︎ .
 . . . . ♙ ♙ . .
 . ♗ . ♙ . . . .
 ♙ ♙ . . . ♔ ♖ .
 . ♖ . . . . . .


Nodes searched: 21795155, evaluation is 265
move 39: black moves rook from f8 to f4 capturing white pawn at f4 (Rf8xf4 - elapsed: 52.923748s)
 . . . ♞ . . . .
 . . . . . . ♜ ♟︎
 . . . . ♟︎ . ♚ .
 . . . . . . ♟︎ .
 . . . . ♙ ♜ . .
 . ♗ . ♙ . . . .
 ♙ ♙ . . . ♔ ♖ .
 . ♖ . . . . . .


Nodes searched: 2147051, evaluation is -15
move 40: white moves king from f2 to e2 (Kf2e2 - elapsed: 5.126184s)
 . . . ♞ . . . .
 . . . . . . ♜ ♟︎
 . . . . ♟︎ . ♚ .
 . . . . . . ♟︎ .
 . . . . ♙ ♜ . .
 . ♗ . ♙ . . . .
 ♙ ♙ . . ♔ . ♖ .
 . ♖ . . . . . .


Nodes searched: 6341431, evaluation is 270
move 40: black moves pawn from e6 to e5 (e6e5 - elapsed: 16.206013s)
 . . . ♞ . . . .
 . . . . . . ♜ ♟︎
 . . . . . . ♚ .
 . . . . ♟︎ . ♟︎ .
 . . . . ♙ ♜ . .
 . ♗ . ♙ . . . .
 ♙ ♙ . . ♔ . ♖ .
 . ♖ . . . . . .


Nodes searched: 5842929, evaluation is 105
move 41: white moves rook from b1 to g1 (Rb1g1 - elapsed: 16.329716s)
 . . . ♞ . . . .
 . . . . . . ♜ ♟︎
 . . . . . . ♚ .
 . . . . ♟︎ . ♟︎ .
 . . . . ♙ ♜ . .
 . ♗ . ♙ . . . .
 ♙ ♙ . . ♔ . ♖ .
 . . . . . . ♖ .


Nodes searched: 7245937, evaluation is 270
move 41: black moves pawn from h7 to h6 (h7h6 - elapsed: 18.414320s)
 . . . ♞ . . . .
 . . . . . . ♜ .
 . . . . . . ♚ ♟︎
 . . . . ♟︎ . ♟︎ .
 . . . . ♙ ♜ . .
 . ♗ . ♙ . . . .
 ♙ ♙ . . ♔ . ♖ .
 . . . . . . ♖ .


Nodes searched: 18194724, evaluation is -5
move 42: white moves rook from g1 to f1 (Rg1f1 - elapsed: 45.918350s)
 . . . ♞ . . . .
 . . . . . . ♜ .
 . . . . . . ♚ ♟︎
 . . . . ♟︎ . ♟︎ .
 . . . . ♙ ♜ . .
 . ♗ . ♙ . . . .
 ♙ ♙ . . ♔ . ♖ .
 . . . . . ♖ . .


Nodes searched: 7878986, evaluation is 265
move 42: black moves knight from d8 to c6 (Nd8c6 - elapsed: 23.399416s)
 . . . . . . . .
 . . . . . . ♜ .
 . . ♞ . . . ♚ ♟︎
 . . . . ♟︎ . ♟︎ .
 . . . . ♙ ♜ . .
 . ♗ . ♙ . . . .
 ♙ ♙ . . ♔ . ♖ .
 . . . . . ♖ . .


Nodes searched: 17666937, evaluation is 115
move 43: white moves rook from f1 to f4 capturing black rook at f4 (Rf1xf4 - elapsed: 56.473633s)
 . . . . . . . .
 . . . . . . ♜ .
 . . ♞ . . . ♚ ♟︎
 . . . . ♟︎ . ♟︎ .
 . . . . ♙ ♖ . .
 . ♗ . ♙ . . . .
 ♙ ♙ . . ♔ . ♖ .
 . . . . . . . .


Nodes searched: 1038912, evaluation is 265
move 43: black moves pawn from e5 to f4 capturing white rook at f4 (e5xf4 - elapsed: 2.710201s)
 . . . . . . . .
 . . . . . . ♜ .
 . . ♞ . . . ♚ ♟︎
 . . . . . . ♟︎ .
 . . . . ♙ ♟︎ . .
 . ♗ . ♙ . . . .
 ♙ ♙ . . ♔ . ♖ .
 . . . . . . . .


Nodes searched: 5228910, evaluation is 40
move 44: white moves bishop from b3 to a4 (Bb3a4 - elapsed: 14.059958s)
 . . . . . . . .
 . . . . . . ♜ .
 . . ♞ . . . ♚ ♟︎
 . . . . . . ♟︎ .
 ♗ . . . ♙ ♟︎ . .
 . . . ♙ . . . .
 ♙ ♙ . . ♔ . ♖ .
 . . . . . . . .


Nodes searched: 8766066, evaluation is 265
move 44: black moves rook from g7 to f7 (Rg7f7 - elapsed: 20.273043s)
 . . . . . . . .
 . . . . . ♜ . .
 . . ♞ . . . ♚ ♟︎
 . . . . . . ♟︎ .
 ♗ . . . ♙ ♟︎ . .
 . . . ♙ . . . .
 ♙ ♙ . . ♔ . ♖ .
 . . . . . . . .


Nodes searched: 3379284, evaluation is 115
move 45: white moves king from e2 to d1 (Ke2d1 - elapsed: 10.223070s)
 . . . . . . . .
 . . . . . ♜ . .
 . . ♞ . . . ♚ ♟︎
 . . . . . . ♟︎ .
 ♗ . . . ♙ ♟︎ . .
 . . . ♙ . . . .
 ♙ ♙ . . . . ♖ .
 . . . ♔ . . . .


Nodes searched: 8975861, evaluation is 270
move 45: black moves rook from f7 to f6 (Rf7f6 - elapsed: 21.053238s)
 . . . . . . . .
 . . . . . . . .
 . . ♞ . . ♜ ♚ ♟︎
 . . . . . . ♟︎ .
 ♗ . . . ♙ ♟︎ . .
 . . . ♙ . . . .
 ♙ ♙ . . . . ♖ .
 . . . ♔ . . . .


Nodes searched: 2737106, evaluation is 120
move 46: white moves rook from g2 to c2 (Rg2c2 - elapsed: 8.280330s)
 . . . . . . . .
 . . . . . . . .
 . . ♞ . . ♜ ♚ ♟︎
 . . . . . . ♟︎ .
 ♗ . . . ♙ ♟︎ . .
 . . . ♙ . . . .
 ♙ ♙ ♖ . . . . .
 . . . ♔ . . . .


Nodes searched: 2575399, evaluation is 155
move 46: black moves knight from c6 to b4 (Nc6b4 - elapsed: 7.842264s)
 . . . . . . . .
 . . . . . . . .
 . . . . . ♜ ♚ ♟︎
 . . . . . . ♟︎ .
 ♗ ♞ . . ♙ ♟︎ . .
 . . . ♙ . . . .
 ♙ ♙ ♖ . . . . .
 . . . ♔ . . . .


Nodes searched: 808371, evaluation is 20
move 47: white moves bishop from a4 to e8 (Ba4e8 - elapsed: 2.703844s)
 . . . . ♗ . . .
 . . . . . . . .
 . . . . . ♜ ♚ ♟︎
 . . . . . . ♟︎ .
 . ♞ . . ♙ ♟︎ . .
 . . . ♙ . . . .
 ♙ ♙ ♖ . . . . .
 . . . ♔ . . . .


Nodes searched: 206877, evaluation is 155
move 47: black moves king from g6 to g7 (Kg6g7 - elapsed: 0.703987s)
 . . . . ♗ . . .
 . . . . . . ♚ .
 . . . . . ♜ . ♟︎
 . . . . . . ♟︎ .
 . ♞ . . ♙ ♟︎ . .
 . . . ♙ . . . .
 ♙ ♙ ♖ . . . . .
 . . . ♔ . . . .


Nodes searched: 2186698, evaluation is 5
move 48: white moves rook from c2 to c7 (Rc2c7 - elapsed: 6.358397s)
 . . . . ♗ . . .
 . . ♖ . . . ♚ .
 . . . . . ♜ . ♟︎
 . . . . . . ♟︎ .
 . ♞ . . ♙ ♟︎ . .
 . . . ♙ . . . .
 ♙ ♙ . . . . . .
 . . . ♔ . . . .


Nodes searched: 454981, evaluation is 140
move 48: black moves king from g7 to f8 (Kg7f8 - elapsed: 1.657131s)
 . . . . ♗ ♚ . .
 . . ♖ . . . . .
 . . . . . ♜ . ♟︎
 . . . . . . ♟︎ .
 . ♞ . . ♙ ♟︎ . .
 . . . ♙ . . . .
 ♙ ♙ . . . . . .
 . . . ♔ . . . .


Nodes searched: 1433231, evaluation is 15
move 49: white moves bishop from e8 to b5 (Be8b5 - elapsed: 5.430552s)
 . . . . . ♚ . .
 . . ♖ . . . . .
 . . . . . ♜ . ♟︎
 . ♗ . . . . ♟︎ .
 . ♞ . . ♙ ♟︎ . .
 . . . ♙ . . . .
 ♙ ♙ . . . . . .
 . . . ♔ . . . .


Nodes searched: 1170440, evaluation is 140
move 49: black moves knight from b4 to a2 capturing white pawn at a2 (Nb4xa2 - elapsed: 3.511827s)
 . . . . . ♚ . .
 . . ♖ . . . . .
 . . . . . ♜ . ♟︎
 . ♗ . . . . ♟︎ .
 . . . . ♙ ♟︎ . .
 . . . ♙ . . . .
 ♞ ♙ . . . . . .
 . . . ♔ . . . .


Nodes searched: 461758, evaluation is 5
move 50: white moves rook from c7 to c8 (Rc7c8 - elapsed: 3.629043s)
 . . ♖ . . ♚ . .
 . . . . . . . .
 . . . . . ♜ . ♟︎
 . ♗ . . . . ♟︎ .
 . . . . ♙ ♟︎ . .
 . . . ♙ . . . .
 ♞ ♙ . . . . . .
 . . . ♔ . . . .


Nodes searched: 260617, evaluation is 145
move 50: black moves king from f8 to e7 (Kf8e7 - elapsed: 0.749278s)
 . . ♖ . . . . .
 . . . . ♚ . . .
 . . . . . ♜ . ♟︎
 . ♗ . . . . ♟︎ .
 . . . . ♙ ♟︎ . .
 . . . ♙ . . . .
 ♞ ♙ . . . . . .
 . . . ♔ . . . .
```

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

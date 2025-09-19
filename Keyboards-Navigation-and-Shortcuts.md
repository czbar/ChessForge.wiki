
`→` - in the Games, Study and Exercises views, activates the next move

`←` - in the Games, Study and Exercises views, activates the previous move

`↑` - in the Games, Study and Exercises views, when the cursor is on the move where a variation splits, activates the previous branch variation;
      in Chapters View activates the previous Chapter, Game or Exercise

`↓` - in the Games, Study and Exercises views, when the cursor is on the move where a variation splits, activates the next branch variation;
      in Chapters View activates the next Chapter, Game or Exercise

`Home` - in the Games, Study and Exercises views, activates the starting position
               
`End` - in the Games, Study and Exercises views activates the ending position of the current line

`Shift` + `↑` - in the Games, Study and Exercises views, activates the first move of the current line
               
`Shift` + `↓` - in the Games, Study and Exercises views, activates the last move of the current line


`F2` - enables or disables the engine (same as using the `Engine` toggle button)

`F3` - runs the `Find Identical Positions` function, which finds all occurrences of this position in the workbook."

`Shift` + `F3` - runs the 'Identical Positions' function, where the user enters a specific FEN, and the system finds all its occurrences in the workbook


`Ctrl` + `A` - in the Games, Study, and Exercises views, highlights the tree from the selected move and copies it to the clipboard.

`Ctrl` + `B` — In Training mode, when there are multiple variations at a specific move, this shortcut returns to the beginning of the training and, after the user’s move, advances to the next variation.

`Ctrl` + `C` - in the Games, Study and Exercises views copies highlighted moves to the clipboard

`Ctrl` + `D` - in the Chapters view, moves the chapter, game or exercise down the list

`Ctrl` + `E` - in the Games, Study, and Exercises views, copy FEN to the clipboard.

`Ctrl` + `F` - flips the main chessboard.

`Ctrl` + `I` - in the Games, Study, and Exercises views, inserts a diagram after the move.

`Ctrl` + `J` - in the Games, Study, and Exercises views, inserts a diagram before the move. This may be useful when there are multiple variations at a specific move, as inserting a diagram immediately after the move could be misleading.

For example, after 1.e4 we have two variations: 1...c5 2.Nf3 and 1...d5 2.exd5. If a diagram is inserted after 1...c5, the move 1...d5 would be shown next, which can be misleading, since it cannot be played in that diagram position (1...c5 has already been made). Inserting the diagram before the move 1...d5 solves the problem, as it shows the position after 1.e4, and the following move 1...d5, can be played in that diagram position.

`Ctrl` + `K` - When the Engine function is on, it enables or disables overwriting of the existing evaluations. This is helpful if you've previously run the 'Evaluate' function with a long time-per-move and now want to briefly check engine suggestions without losing the detailed evaluation. A message will appear below the main board: 'Position evaluation will no longer be updated' or 'Position evaluation will now be updated.

`Ctrl` + `L` - in the Games, Study, and Exercises views, highlights the whole line of the selected move and copies it to the clipboard.

`Ctrl` + `N` — In Training mode, when there are different variations at a specific move, this shortcut goes to the next variation after the system’s move is made. For example, after 1.e4 the study may include 1...c5 and 1...d5. In Training mode, if I play 1.e4 and the system responds with 1...c5, using this shortcut changes the system’s move to the next variation, 1...d5.

`Ctrl` + `P` — In Training mode, when there are different variations at a specific move, this shortcut goes to the previous variation after the system’s move is made. For example, after 1.e4 the study may include 1...c5 and 1...d5. In Training mode, if I play 1.e4 and the system responds with 1...d5, using this shortcut changes the system’s move to the previous variation, 1...c5.

`Ctrl` + `S` - saves the current Workbook

`Ctrl` + `T` - creates a thumbnail for the current chapter, game or exercise. For more details see [Chapter Thumbnail](Assigning-Chapter-Thumbnail-and-Auto-Assigning-Game-Thumbnails-across-Chapters), [Game Thumbnail](Game-Thumbnail), [Exercise Thumbnail](Exercise-Thumbnail)

`Ctrl` + `U` - in Chapters view, moves the chapter, game or exercise up the list

`Ctrl` + `V` - in the Games, Study and Exercises views, pastes moves stored in the clipboard into the current position. This will only happen when all the moves are legal, otherwise Chess Forge will return an error providing details of the illegal move ("Error pasting variation from the Clipboard")

`Ctrl` + `X` - in the Games, Study and Exercises views cuts the highlighted moves to the clipboard


***

There are also 10 keyboards shortcuts that work only in the `Intro` section for inserting chess figurines. For more details see [Using Figurines section](Intro-Editor#Using-Figurines):

* `Left Alt` + `K` for the White King
* `Left Alt` + `Q` for the White Queen
* `Left Alt` + `R` for the White Rook
* `Left Alt` + `B` for the White Bishop
* `Left Alt` + `N` for the White Knight
* `Shift` + `Left Alt` + `K` for the Black King
* `Shift` + `Left Alt` + `Q` for the Black Queen
* `Shift` + `Left Alt` + `R` for the Black Rook
* `Shift` + `Left Alt` + `B` for the Black Bishop
* `Shift` + `Left Alt` + `N` for the Black Knight


***

There are also 6 keyboard shortcuts that can be used to nominate the specific color while drawing circles and arrows on the board with a mouse drag. For more details see [Drawing arrows and circles on the chessboard](Drawing-Arrows-and-Circles):
* `LEFT SHIFT` for yellow
* `LEFT CTRL` for red
* `LEFT ALT` for blue
* `RIGHT SHIFT` for orange
* `RIGHT CTRL` for purple
* `RIGHT ALT` for brown

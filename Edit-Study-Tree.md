### Alternative Moves

To add alternative moves to the Study Tree, go to a specific position on a chess board (red below) and play through all sub-variations so the system can write them down (green below). If there are more than 2 alternatives, Chess Forge will display a table for an easy reference (blue below).

<img src="https://user-images.githubusercontent.com/110824781/215440242-e868237d-8d33-4b25-8288-721081077cba.png" Width=1000 />

### Promoting Line

If you want to make a specific alternative move a main line, go to the move and using right click menu select Promote Line option (red below):

<img src="https://user-images.githubusercontent.com/110824781/215459179-7bb6420b-5d96-4131-9097-fa92606c7505.png" Width=1000 />

In the above example, system converted sub-variation 3...g5 to main line (red below) and demoted sub-variation 3...d6 to alternative line (green below):

<img src="https://user-images.githubusercontent.com/110824781/215479407-5b5ccd24-0813-4ed2-b55b-a321ca75cf61.png" Width=1000 />

### Deleting Moves

To delete a move, highlight it and using right click menu select Delete Moves from Here option (red below)

<img src="https://user-images.githubusercontent.com/110824781/215482265-6bc7976e-0698-4ae5-a611-65cff1482876.png" Width=1000 />

System will delete the selected move and all moves following it. In our example above, the sub-variation 3...d5 was deleted (red below)

<img src="https://user-images.githubusercontent.com/110824781/215483196-abfd905d-cb30-4fb5-86b1-4f2f5fe18114.png" Width=1000 />

### Moving Line to another Chapter

If want to move a specific line into a new Chapter, go to the relevant move and using right click menu select Create New Chapter from Line (red below):

<img src="https://user-images.githubusercontent.com/110824781/215464045-b7a600ae-e508-4641-af3d-6dd49d7a2adb.png" Width=1000 />

In Create New Chapter dialog box fill in Chapter Title (red below) and select required option to delete/keep line in the original chapter and to open new chapter (green below):

<img src="https://user-images.githubusercontent.com/110824781/215465074-d0a34f12-3f17-4f76-acbf-827be433dad4.png" Width=1000 />

In our example above, system created a new Chapter (red below) and deleted 1.e4 line from the original Chapter.

![image](https://user-images.githubusercontent.com/110824781/215465798-cfa48d3d-d90c-480a-bfe9-cc84387d503b.png)

### Annotation Editor 

You can use Annotation Editor to insert text comment (red below) and NAGs (Numeric Annotation Glyphs) to evaluate a move or a position (green below), see [Annotation Editor](Annotation-Editor)

<img src="https://user-images.githubusercontent.com/110824781/215462542-a47ac70b-539a-48cb-aa97-d35465c936ee.png" Width=1000 />

### Engine

You can turn on the Engine button to use Stockfish Engine to analyse the position on the chess board. The engine return 5 best lines for the side that is on the move (red below):

![image](https://user-images.githubusercontent.com/110824781/215466878-071234bd-4f15-49f2-a58e-e29d681dac85.png)

### Explorers

You can turn on the Explorers button to connect with Lichess.

If a current position is in the opening stage, the system displays the opening details including result statistics and up to 15 top rated players Games (red below)

<img src="https://user-images.githubusercontent.com/110824781/215445849-6d488546-9422-4d88-a079-900e9ddb9f5d.png" Width=1000 />

If a current position is in the ending stage with up to 7 pieces on the board, the system displays wining, drawing and losing moves from Tablebase. For winning moves, the additional information is displayed in 2 columns (blue below):
* DTZ - Depth to Zeroing representing the number of moves till a Pawn is pushed or a capture is made
* DTM - Depth to Mate representing the number of moves to Mate) columns:

<img src="https://user-images.githubusercontent.com/110824781/215476676-026d9b0b-5e7f-4c86-b603-389293a5e5ab.png" Width=1000 />

### Scoresheet 

When working with large chapters and going to previous moves, it is easy to get lost among multitude of sub-variations. The Scoresheet window shows you a simple view of the variation you are in without any sub-variations and comments (red below):

<img src="https://user-images.githubusercontent.com/110824781/215480113-d32aa27b-be89-45d1-9d25-329e35ffdbd4.png" Width=1000 />

### Evaluate Position and Line

You can go to a specific position in your Study Tree (red below) and using right click menu run Evaluate Position (green above) or Evaluate Line (purple below) functions:

<img src="https://user-images.githubusercontent.com/110824781/215479600-3b1dbd05-33d3-4a60-8543-c36bf1509636.png" Width=1000 />

This will populate Ev column of the Scoresheet for the current move (green below) or for all moves starting from the current move (purple below):

![image](https://user-images.githubusercontent.com/110824781/215481437-a5b6d353-6eb4-477a-b604-f34568ca1767.png)


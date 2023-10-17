To open Application Option select `View > Application Options` (red below):

<img src="https://github.com/czbar/ChessForge/assets/110824781/ef3a8341-85c3-4704-a99a-95cb1ed884aa" Width=300 />

&nbsp;

This dialog allows you to set application-wide configuration parameters.

<img src="https://github.com/czbar/ChessForge/assets/110824781/d0afef89-c23d-4497-a981-81cced8b7380)" Width=400 />

## Language / Notation

**Language list** - allows you to select one of the supported languages. The application must be restarted for the change to take effect.

**Use Figurines** - the program will use Unicode symbols for the pieces rather than letters: ♖♘♗♕♔

## Views

**Show Moves at Fork** - whether to show a helper table (a.k.a. `EdytaMatrix`) with options when there are more than 2 branches in the variation tree at the selected move.

<img src="https://user-images.githubusercontent.com/7270924/236580779-35a9d3c5-ad4c-4277-aa85-6a776acf942b.png" Width=600 />

&nbsp;

**Sound on** - whether to play move sounds. 

## Move Replay

**Auto Speed** - the pace at which the game is auto-replayed (e.g., after the user double clicks a move in the Scoresheet)

**Allow Mouse Wheel** - if checked, the mouse wheel can be used to scroll through the game notation.

## Engine Options Button

<img src="https://github.com/czbar/ChessForge/assets/110824781/473b4f0d-4e73-4d7f-89c6-4ac67ebab491" Width=600 />

### Engine Executable

Click on the ellipsis button to open a dialog that will allow you to select the engine executable.

### During Evaluation

**Time per Move** - time, in seconds, that the engine will use to search for the best move while evaluating a position in analysis mode. 

**Top Lines to Show** - the number of best lines analyzed by the engine in the position. Note that the lower this number (the lowest being 1) the better the engine performs. 

### During a Game

**Time per Move** - time, in seconds, that the engine will use to search for the best move while playing a game against the user. 

**Selection Accuracy and Centipawn Range** - this parameter can be set up using Selection Accuracy slider or Centipawn Range box (change in one adjusts the other). It represents the range of best moves the engine randomly selects while playing. For example, selection Accuracy 100% (Centipawn Range 0) forces the engine to always play the best move. Default setup Centipawn Range 32 will force the computer to select randomly any move within 0.32 from the best evaluation move (e.g. if the best move has evaluation +2.00 the computer can play any move evaluated from the range 1.68 to 2.00)

### Process Parameters

**Thread Count** - number of threads used by the engine. Most engines will perform best if this is equals the number of cores on the PC.

**Hash Table** - memory size to use by the engine for caching.
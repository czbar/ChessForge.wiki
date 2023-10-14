To open Application Option select `View > Application Options` (red below):

<img src="https://github.com/czbar/ChessForge/assets/110824781/ef3a8341-85c3-4704-a99a-95cb1ed884aa" Width=250 />

&nbsp;

This dialog allows you to set application-wide configuration parameters.

![image](https://github.com/czbar/ChessForge/assets/110824781/d0afef89-c23d-4497-a981-81cced8b7380)

# Language / Notation

**Language list** - allows you to select one of the supported languages. The application must be restarted for the change to take effect.

**Use Figurines** - the program will use Unicode symbols for the pieces rather than letters: ♖♘♗♕♔

# Views

**Show Moves at Fork** - whether to show a helper table (a.k.a. `EdytaMatrix`) with options when there are more 2 branches in the variation tree at the selected move.

**Sound On** - to turn the sound on/off when making moves

# Move Replay

**Auto Speed** - the pace at which the game is auto-replayed (e.g., after the user double clicks a move in the Scoresheet)

**Allow Mouse Wheel** - if checked, the mouse wheel can be used to scroll through the game notation.

# Engine Options 
# Engine Executable

Click on the ellipsis button to open a dialog that will allow you to select the engine executable.

# Engine Parameters

**Game Move Time** - time, in seconds, that the engine will use to search for the best move while playing a game against the user. 

**Evaluation Time** - time, in seconds, that the engine will use to search for the best move while evaluating a position in analysis mode. 

**Multiple Lines** - the number of best lines analyzed by the engine in the position. Note that the lower this number (the lowest being 1) the better the engine performs. 

**Move Selection** - when the engine selects a move while playing a game, it will randomize the response if there is a move, or moves, within the centipawn value specified here.

**Thread Count** - number of threads used by the engine. Most engines will perform best if this is equals the number of cores on the PC.

**Hash Table** - memory size to use by the engine for caching.

![image](https://user-images.githubusercontent.com/7270924/236580779-35a9d3c5-ad4c-4277-aa85-6a776acf942b.png)


**Sound on** - whether to play move sounds. 

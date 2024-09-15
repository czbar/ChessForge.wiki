The main elements of the Chess Forge's application window are shown in the picture below:

<img src="https://github.com/user-attachments/assets/150151e1-a0d8-4ef8-a3b6-5156275360ba"
Width=1500 />

## Screen Components

### Main Menu

The main menu of the application.

### Main Chessboard

This is always visible, showing the position selected in the `Main View`, or the initial position if none selected. The color of the board changes depending of what type of the `Main View` is currently open.

### Evaluation Bar

Visually shows which side has an advantage. It is displayed only if the evaluation has been performed by the engine for the current position.

### Main View

Most of the user interactions will occur in this tabbed view. There 6 types of views that can be opened here:
* Chapters
* Study
* Games
* Exercises
* Bookmarks
* Intro - this view is optional and will only exist when `Create Intro for This Chapter` (red below) is run in `Chapters` view (for more details see [Creating Chapter Intro](Creating-Chapter-Intro)):

<img src="https://github.com/czbar/ChessForge/assets/110824781/ea5bbeb0-7544-4b0b-8c37-559c16474127" Width=250 />

&nbsp;

When the application switches to the Training mode, all these views will be hidden and the Training view will be shown instead (for more details see [Playing in Training Mode](Playing-in-Training-Mode)).

### Scoresheet

Keeps track of the line currently selected in the `Main View`. It is only visible when the Study or Games view is open.

### Hints / Engine Lines

Displays contextual hints and information for the user.

When the engine is running, depending on the current application mode, this box may show engine lines instead. For example, the lines will be shown when the user is browsing the `Study Tree` or `Games` but will be hidden when the user is solving an Exercise.

### Evaluation Chart

A visual representation of position evaluation in a chess game, allowing you to track shifts in a side's dominance move by move.

### Explorer

If the `Explorers` are turned on, depending on the currently selected position, this window will show either the `Opening Stats` or the `Endgames Tablebase`.

### Top Games

Shows the list of the top master games from the lichess.org database for the selected position. 

## Switches

### Auto Save

When turned on, the program will keep automatically saving the currently open Workbook at regular intervals and will also save the Workbook on closing, without prompting the user.

### Font Size

The 3 icons here allow the user to increase or decrease the font size and also switch between the fixed and variable size. If the latter is selected, then the font of the text in variation trees will decrease for sidelines.  

### Explorer On/Off

Shows or hides the `Explorer` window along with the `Top Games` one.

### Engine On/Off

The user can use this switch to turn the engine on or off when permitted (e.g., the program will not allow the user to turn the engine on during a game against it).

### Chart On/Off

The user can use this switch to turn the chart on or off. The chart will only be displayed when there are at least 2 moves with evaluations. Turning the engine on hides the chart and turning it off while the chart toggle is on shows it again.
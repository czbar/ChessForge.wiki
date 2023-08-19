The main components of the Chess Forge's application windows are shown in the picture below:

![image](https://github.com/czbar/ChessForge/assets/7270924/17c74843-c670-4508-9128-997e64c937ae)

### Main Chessboard

This is always visible, showing the position selected in the `Main View`, or the initial position if none selected. The color of the board changes depending of what type of the `Main View` is currently open.

### Main View

Most of the user interactions will occur in this tabbed view. There 5 types of views that can be opened here:
* Chapters
* Study
* Games
* Exercises
* Bookmarks

When the application switches to the Training mode, all these views will be hidden and the Training view will be shown instead.

### Scoresheet

Keeps track of the line currently selected in the Main View. It is only visible when the Study or Games view is open.

### Hints Box

Displays contextual hints and information for the user.

When the engine is running, depending on the current application mode, this box may show engine lines instead. For example, the lines will be shown when the user is browsing the Study Tree or Games but will be hidden when the user is solving an Exercise.

### Explorer

If the Explorers are turned on, depending on the currently selected position, this window will show either the Opening Stats or the Endgame Tablebase.
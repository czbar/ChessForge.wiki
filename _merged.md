## Installation
* [Download and Installation](Installation)
## Application
* [User Interface](Graphical-User-Interface)
* [Keyboard Navigation and Shortcuts](Keyboards-Navigation-and-Shortcuts)
* [Application Options](Application-Options-Dialog)
* [Engine Options](Engine-Options-Dialog)
* [Connecting Chess Forge to Chess Engine](Connecting-Chess-Forge-to-Chess-Engine)
* [Chessboard Colors](Chessboard-Selection-Dialog)
## Workbooks
* [Workbook Structure: Chapters with Intro, Study Tree, Model Games, Exercises, Bookmarks](Workbook-Structure)
* [Workbook Options](Workbook-Options)
* [Opening a Workbook](Opening-a-Workbook)
* [Online Libraries](Online-Libraries)
* [Creating a Private Online Library](Creating-a-Private-Online-Library)

## Main Views
* [Working with Moves and Lines: Adding, Deleting, Duplicating Moves; Inserting Null Moves; Promoting, Reordering and Moving Lines](Working-with-Moves-and-Lines)
* [Drawing arrows and circles on the chessboard](Drawing-Arrows-and-Circles)
* [Annotation Editor: Comments, NAGs, References and Quiz Points](Annotation-Editor)
* [Scoresheet](Scoresheet)
* [Explorer and Tablebase](Explorer-and-Tablebase)
* [Engine and Evaluation: Pasting Engine Lines, Bad Move Detection, Do Not Update Position Evaluation, Deleting Evaluation](Engine-and-Evaluation)
* [Finding Positions](Finding-Positions)
* [Thumbnails](Thumbnails)
* [Diagrams](Diagrams)
## Chapter
* [Creating Chapter](Creating-Chapter)
* [Merging Chapters](Merging-Chapters)
* [Splitting Chapter](Splitting-Chapter)
* [Matching Games to Chapters by ECO](Matching-Games-to-Chapters-by-ECO)
* [Copying Games and Exercises between Chapters](Copying-Games-and-Exercises-between-Chapters)
* [Moving Games and Exercises between Chapters](Moving-Games-and-Exercises-between-Chapters)
* [Assigning ECOs to Chapter Items](Assigning-ECOs-to-Chapter-Items)
* [Sorting Games across Chapters](Sorting-Games-across-Chapters)
* [Regenerating Chapter Study from Games](Regenerating-Study-from-Games)
* [Chapter and Workbook Statistics](Statistics)
## Intro
* [Creating Chapter Intro](Creating-Chapter-Intro)
* [Intro Editor](Intro-Editor)
## Study Tree
* [Creating Study Tree](Creating-Study-Tree)
* [Importing Study Tree](Importing-Study-Tree)
* [Self Indexing View](Self-Indexing-View)
## Games
* [Games View](Games-View)
* [Creating a New Game](Creating-a-New-Game)
* [Game Header Editor](Game-Header-Editor)
* [Navigating Games](Navigating-Games)
* [Importing or Downloading Games](Importing-or-Downloading-Games)
* [Finding Games](Finding-Games)
* [Deleting Games](Deleting-Games)
## Exercises
* [Exercises View](Exercises-View)
* [Creating a New Exercise](Creating-a-New-Exercise)
* [Exercise Header Editor](Exercise-Header-Editor)
* [Navigating Exercises](Navigating-Exercises)
* [Entering Solution for the Exercise](Entering-Solution-for-the-Exercise)
* [Showing Exercise Solutions](Showing-Exercise-Solutions)
* [Solving an Exercise](Solving-an-Exercise)
* [Importing Exercises](Importing-Exercises)
* [Deleting Exercises](Deleting-Exercises)
## Bookmarks
* [Creating Bookmarks](Creating-Bookmarks)
* [Deleting Bookmarks](Deleting-Bookmarks)
* [Filtering Bookmarks](Filtering-Bookmarks)
* [Working with Bookmarks](Working-with-Bookmarks)
## Training
* [Starting Training](Starting-Training)
* [Playing in Training Mode](Playing-in-Training-Mode)
* [Saving Training](Saving-Training)


\newpage

## Standard installation
* Navigate to [the Source Forge site ](https://sourceforge.net/projects/chessforge/). Click the green Download button that will trigger the download of the installer file `ChessForge.msi`. 
* Run the downloaded file e.g., by double clicking it, or by selecting `Install` from the context (right click) menu.
* Once the installation has finished, start **Chess Forge** by double clicking its desktop icon or searching for it in your Windows Start menu.

### Windows and Browser Warnings

Although the application is digitally signed your Windows system and/or your browser will still likely issue some warnings.

For example, it you are using the Edge browser you may see this warning first
 
![image](https://user-images.githubusercontent.com/7270924/234272394-796b1abc-3fb8-48df-97e1-eaffe56cfaea.png)

where you need to click on the triple-dot symbol and select `Keep` from the list of options that will pop-up.


Here it may warn you again


<img src="https://github.com/czbar/ChessForge/assets/110824781/7c8495ca-28b5-4902-854d-1ecece69ffac" Width=300 />

&nbsp;

where you need to click `Show More` and then choose `Keep Anyway`.

Once you have downloaded the distribution over the browser's objection and start the installation, you may get this message:

<img src="https://user-images.githubusercontent.com/7270924/234276449-b28ca428-e06f-4b18-ac7f-e0edf33c9142.png" Width=250 />

&nbsp;

Click on `More Info` and then select `Run Anyway`.

## Portable Installation

* Navigate to the `Files` folder on [the Source Forge site ](https://sourceforge.net/projects/chessforge/files/).
* Select the subfolder with the latest version number and choose one of the two distributions there: 
* * The package named `SourceForgeFull.zip` contains all required components including the Stockfish engine.
* * The package named `SourceForge.zip` has the same content except for the engine so it is many times smaller. 
* Unzip the package in a folder of your choice and run `ChessForge.exe`.

With this method you can run **Chess Forge** from anywhere including from a USB drive, where you can keep the program and all its data.

Here too, your Windows system will likely warn you that you are running an application from an "unknown source".


\newpage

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

### Evaluation Chart

A visual representation of position evaluation in a chess game, allowing you to track shifts in a side's dominance move by move.

### Hints / Engine Lines

Displays contextual hints and information for the user.

When the engine is running, depending on the current application mode, this box may show engine lines instead. For example, the lines will be shown when the user is browsing the `Study Tree` or `Games` but will be hidden when the user is solving an Exercise.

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

The user can use this switch to turn the engine on or off when permitted (e.g., the program will not allow the user to turn the engine on while solving an exercise).

### Chart On/Off

The user can use this switch to turn the chart on or off.

\newpage


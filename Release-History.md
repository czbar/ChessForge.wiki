## Version 1.15.0 under development

**TO BE RELEASED** June 2026

- Resizing adjusted per app window width/height ratio i.e. no more unused/blank spaces at the edge.

- Ability to change the height of the Explorer row (implemented horizontal "splitter" in addition to previously implemented vertical "splitter" for adjusting the chessboard's size).

- `Find Position` in PGN files across the selected directory and subdirectories.

- Fixed handling of decimal point versus decimal comma in `Evaluation Chart` and `Bad Move Detection` (e.g. one symptom was that on systems with a decimal comma, workbooks imported from the public library would show "dead" evaluation line).

- Clicking on a reference opens the target on the current move.

- References moved up the variation tree when moves/lines with references deleted.

- Evaluation / Comment icons are enlarged when `Application Options -> Large Menu Font` selected.  

- Ability to pre-edit the base name for chapters resulting from chapter splitting.


**Pre-release version 1.14.10** with the above functionality available here:

- [Windows Installer](https://chessforge.sourceforge.io/Releases/latest/ChessForge.msi)

- [Portable Installation with Stockfish 16](https://chessforge.sourceforge.io/Releases/latest/ChessForgeFull.zip)

- [Portable Installation without engine](https://chessforge.sourceforge.io/Releases/latest/ChessForge.zip)

## Version 1.14.3 

March 2026

Addresses [a major breaking change in Lichess API](https://lichess.org/@/thibault/blog/the-opening-explorer-now-requires-authentication/FSWh9Zg3)

- Prompts users to create a lichess token and set it in Chess Forge.

- Ability to display a custom, web-controlled message to users upon start-up. 

## Version 1.14.2
February 2026

- Fixed setting User-Agent (was causing query size problems requiring restart of the app to get queries working again).

- Reference usage finder.

## Version 1.14.1
February 2026

- Set User-Agent in Lichess Http queries as is required now.

- Avoid scrolling back to selected move when adjusting index depth.

- Include references in when copying/pasting moves.

- Do not suppress "Too many requests" from Lichess API

- Do not check who is on the move in SearchPositions.


## Version 1.14.0
February 2026

This a maintenance releases with a number of bug fixes and minor improvements.

### New Features and Improvements

* **Training with Random Line selection**

The user can now traverse the training source tree (a Study, a Game or an Exercise) in a methodic order or selecting lines randomly.

<img src="https://github.com/user-attachments/assets/dbe0f62f-3ade-4cbe-8af5-d6970d75ab68" Width=350 />

* **Improved GUI responsiveness in large views**

Faster screen repainting when adding a move in a large tree. 

Much faster Undo Move. The wait cursor appearing much less frequently.

* **Improved auto-scrolling**

When replaying the line using keyboard arrows the view scrolls up before the cursor reaches the last line.
  
* **PGN Parsing improvements**

> - More informative errors when syntax errors encountered.
> - More tolerant handling of bad syntax.
> - Handling of old ChessBase versions' coding for null moves and diagrams.

* **Position Search Retains Last Position**

After the first search in a session, when the user invokes the `Find Positions...` (SHIFT+F3) menu item again, the previous search position is remembered.

There is a new button to replace it with the currently highlighted position (which was automatic, and the only option, in the previous version).

* **Last Sort Criterion Remembered**

Within a session, when sorting games, the last used criterion is remembered.

* **Editable Workbook Version Number**

The workbook's version number is now editable just as the other attributes. Previously it would only change after making a backup copy.

* **Context Menu for Auto-Assessments**

If error detection is configured, the program may produce move assessments (`error` / `blunder`) during a game evaluation.

<img src="https://github.com/user-attachments/assets/216e7baa-03ff-4a57-a67a-2a477ccd9ce3" Width=300 />

If not desired, they can now be conveniently removed via a new context menu.


## Version 1.13.0
September 2025

### New Features

* **Diagrams before Move**

In addition to the ability to insert diagrams immediately after a given move, the user can now insert a diagram **before** move.

<img src="https://github.com/user-attachments/assets/4f01fd37-ac52-4998-8ac8-9ff5b4eaa45c" Width=459 />

As an example, in the screenshot above we want to insert a diagram with the position after 25...Bh5?! However, if we use the option to insert the diagram after this move, we would have it shown before the move 25...Bxd4! which is not ideal.

With this new option the user can insert a diagram **before** 26.Nc2!! showing the position after 25...Bh5?! which is exactly what we want.

* **Ability to Resize the Main Chessboard**

The main chessboard can now be resized to make it smaller and to widen the window with the study/game/exercise text.

<img src="https://github.com/user-attachments/assets/8a838b6c-abe6-4a61-9767-d59ce8c58250" Width=382 />

* **Improved logic for iterating training lines**

The line selection after the user restarts training (via the context menu option `Go to Beginning`) is more intuitive and meets expectations of a typical user. 

* **Ignoring null leaf moves in Training**

Null moves that have no "children" in the source view are no longer shown as alternatives in Training.

* **Context Menus**

Implemented context menus in all main views.

* **Comments in `Guess the Move`**

Comments from the Exercise will now be shown when the user makes their move in the `Guess the Move` solving mode.

* **Hyperlinks in Preamble**

A URL entered in the preamble is now detected and converted into a hyperlink (same way as it has been already in the comments).

## Version 1.12.4
June 2025

Fixes **a blocking issue in Training** introduced in version 1.12.0

### New Features

* **Export to PGN**

Available from the main menu `File->Export->as PGN` 

* **Extended scope of `fork tables`**

In the Study view, fork tables will now show even at 2-way forks (previously a minimum of 3 branches was required).

<img src="https://github.com/user-attachments/assets/f5719cb3-153f-4fb2-8150-54d356215454" Width=600 />


## Version 1.12.0
June 2025

### New Features

* **Visualized material imbalance**

The material differences between White and Black are displayed above the main chessboard. This is on by default and can be hidden via the Application Options dialog.

![image](https://github.com/user-attachments/assets/d73aec41-18c0-4837-be4d-17e05ae295f5)

* **Partial position search**

The **partial** position search allows the user to look for games/exercises where the specified pieces occupy specified squares.  Additionally, it is possible to select squares that must be empty.

<img src="https://github.com/user-attachments/assets/2d2b516c-143a-4207-8ab8-3b93feb35d46" Width=400 />

For example, search configured as above will find all games/exercises where the white bishop can take the h7-pawn with a check.


* **Export diagrams as images**

In order to help with authoring chess publications using Chess Forge, the ability to save diagrams has been added. Any diagram in the Intro, Study, Games or Exercises views can be exported via the `Save Diagram as Picture` context menu option.

<img src="https://github.com/user-attachments/assets/51eab0e3-5652-467c-ae8c-4d6a84dd4d73" Width=250 />

The colors and borders are configurable.  

<img src="https://github.com/user-attachments/assets/1c1e7187-0f6c-45f3-8817-3bf4b7eaf680" Width=350 />


Additionally, the `Chapters -> Save Diagrams as Pictures` main menu option makes it possible to save multiple images with one command.

<img src="https://github.com/user-attachments/assets/a218a48a-36ee-46af-9159-ce5ddf8133b8" Width=350 />


* **Text exports**

The Workbooks (or chapters or individual views) can now be exported as plain text from the main menu selecting `File->Export->as Text`.  

<img src="https://github.com/user-attachments/assets/61f564bf-a1d1-4817-8814-d4a5cfdd2dd2" Width=350 />

In the output text files, the diagrams will be represented by the FEN coded strings.

* **Auto thumbnails**

If the user has not set a thumbnail for the game or the exercise, it will be assumed to be set at a position configured in the Application Options.

This impacts the positions shown on the "floating boards" when hovering over a game / exercise in the Chapters View. Previously, in the absence of a user defined thumbnail, the final position of the game/exercise was shown.

* **Reworked application options dialog**

The Application Options dialog has been reworked to support the new configuration options.

<img src="https://github.com/user-attachments/assets/7a947b56-3fc0-4374-a209-c20ae319b393" Width=300 />


## Version 1.11.0
March 2025

### New Features
* **Ability to paste engine lines into a View**

Invoke the `Paste Engine Lines` dialog by right-clicking over the Engine Lines window. 
The list of engine lines will be displayed for the user to select from.

![image](https://github.com/user-attachments/assets/5976a0ac-06b0-429a-9126-a8680f08357a)

https://github.com/czbar/ChessForge/wiki/Paste-Engine-Lines-Dialog

* **Auto-placement of References**

When editing Studies, we often insert references to Games. Then we may add moves to lines or otherwise edit the view which may leave the reference in a sub-optimal location. Now, the user can request optimal placement of individual references, all references at a given move or all references in the view.

To briefly explain the `optimal placement`: Let's say you entered moves 1.e4 e5 and then added a reference (e.g. via Top Games dialog) to a game in Ruy Lopez between, say, Carlsen and Caruana. Later on, you added moves 2.Nf3 Nc6 3.Bb5 and so on. Now the reference at 1...e5 looks out of place. The program will find the last move in the variation that matches that Carlsen-Caruana game and move the reference there.  

The function is available by right clicking on any reference in the view.

* **Import from multiple PGN files at once**

When importing games from PGN, you can now select multiple PGN files at once. The program will merge in memory them and process in one go.


* **Loosened syntax checks in imported PGN files**

There are all sorts of invalid PGN files out there. While Chess Forge is already quite tolerant (e.g. with regard to numbering moves) it has been brought to our attention that a certain chess application put "illegal" characters in between moves. Chess Forge will now ignore such characters rather than reporting an error and abandoning further processing.

## Version 1.10.1
October 2024

### New Features
* **Insert illustrative diagrams anywhere**

At any move in Study, Games or Exercise tabs you can insert a static diagram. 

![image](https://github.com/user-attachments/assets/6d7b5e06-7050-4a35-9f9c-b6a603c8c26b)

It can be placed before or after any textual comment that may be present using the context menu or a keyboard shortcut.

![image](https://github.com/user-attachments/assets/0170d16e-8d5b-4616-904e-1af4f21d46ed)

Once inserted the context menu will change to allow inverting the diagram (so that the black pieces are at the bottom) or swapping with the textual comment.

![image](https://github.com/user-attachments/assets/8719fc2d-ee8a-42ce-8079-3e69ffe0b72f)


* **Reworked game references. Introduced chapter references**

The previous approach with references being merely marked in a comment and edited via a separate dialog, was deemed inconvenient. Now, the games' titles (white and black players' names) are shown as a clickable link to the referenced game.

![image](https://github.com/user-attachments/assets/4c914ff1-b77e-4ad1-adb1-c0fb4fa12acc)

Chapter references have been implemented in a similar manner. Both Game and Chapter references are now set in the annotations dialog.

![image](https://github.com/user-attachments/assets/e1cab899-737c-4f25-8b9e-18cfa57c5f72)


* **Insert null moves**

In some situations, e.g. illustrating a threat while commenting a game, it may be useful to skip a move for one side and thus play 2 moves for the same side. The empty move will be marked with `---` 

<img src="https://github.com/user-attachments/assets/3d995775-4b8d-49bc-9abf-591699e5dcad" Width=200 />

Use context menu item `Enter null move`.

* **A new line for a comment on the main line**

By default, a comment on a move in the main line will be shown on a separate line. The previous behavior can be restored via the `Application Options` dialog.


## Version 1.9.0
July 2024

### New Features
* **Engine Lines and Evaluation Chart can be displayed simultaneously**

![image](https://github.com/user-attachments/assets/ac6f47c5-3f61-4d0a-9945-25bfea843d7c)

In earlier versions only one or the other could be shown at a time.

* **Export to RTF**

This new feature is released as Beta in this version. Invoked from the main menu `File -> Export as RTF`

* **Re-worked automated blunder detection**

It is now less visually intrusive (no bold red question marks) and includes the engine's best move at the point the blunder was made.

![image](https://github.com/user-attachments/assets/cbf86295-55d8-4b75-ba96-4f798282c408)

* **No evaluation overwrite mode**

Under some circumstances, the user may want to run the engine and see its lines but may not want to have the evaluations updated in the Scoresheet view (e.g. because those evaluations were were carefully worked out previously).  The user can select "Do not update position evaluations" from the Scoresheet's context menu, or press `CTRL-K`.  The engine toggle will turn gray.

* **Quasi-Dark Mode**

Main views (but not dialogs) can be switched to the Dark Mode via `View -> Dark Mode` in the main menu.

* **Re-worked Exit from Training**

Depending on far the training went, exiting it may need responding to multiple prompts. In this version, some convenient shortcuts are offered. 

If the training extended beyond the lines in the source (Study, Game or Exercise), 3 buttons are shown below the Training tab allowing immediate exit with the preferred option.

![image](https://github.com/user-attachments/assets/1a31d26c-1c41-4478-b990-2e2476852333)

Note that the old method is still available from the context menu. There, the user is prompted to selected exit options. 

* **Manually replacing an engine move in Training**

During a training session, the user may want to revisit a certain position and force the engine to make a particular move. This is now available from the Training's context menu "`Replace engine move`". 

* **Persistent "Show All Solutions" configuration**

In some types of Workbooks/Chapters, we do not want to show "Exercises" with the "solutions" hidden by default. Therefore, in this version, the default can be changed via the main menu's `Chapter -> Show Solutions`.

(Note that the Exercises' context menu's  "Show/Hide All Solutions in Chapter" is different in that it is not persisted between sessions.) 


## Version 1.8.0
April 2024

### New Features
* **Evaluation Chart**

![image](https://github.com/czbar/ChessForge/assets/7270924/8d098df1-f5e2-4d1c-8baa-a54c65061da6)

* **Expand/Collapse lines in the Study View**

![image](https://github.com/czbar/ChessForge/assets/7270924/84ba678b-b5b8-4693-af01-0fe628d1c49b)

* **Warning/Info when undoing workbook operations**

![image](https://github.com/czbar/ChessForge/assets/7270924/e6cc451c-17e0-4134-95c9-444421de8460)

* **Reorder lines at a fork**

![image](https://github.com/czbar/ChessForge/assets/7270924/81cafa7f-cc47-4fbf-ad29-482b22f6727f)

* **Paste PGN from the system clipboard** 

![image](https://github.com/czbar/ChessForge/assets/7270924/7e84545f-ed08-4be3-af6f-45051c4ce8e7)

* **[Private Libraries](https://github.com/czbar/ChessForge/wiki/Online-Libraries#private-library)**
* **Undo for insert/import games/exercises/chapters** 
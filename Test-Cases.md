This document lists operations that need to be checked before each release. The instructions are not strictly worded so that they require a tester familiar with the program. The instructions do not explain every step in detail, in part to avoid the need for editing when minor changes in the GUI occur.

The tester is frequently asked to **check GUI and states**. As a minimum, this means checking the visibility and state of the GUI controls but also includes application timers as well as Learning, Training, Evaluation and Game modes/states. Checking those aspects requires using the debug build of the program and requesting debug data to be written out to a file. That is achieved by selecting `Debug -> Dump Timers and States` from the main menu.  

The tester should verify the states against the [States and Modes Matrix](https://github.com/czbar/ChessForge/blob/master/Documentation/StatesAndModesMatrix.xlsx) spreadsheet. 

Here's a screenshot of the current version for convenience.

![image](https://user-images.githubusercontent.com/7270924/188813935-bd4b9daa-842b-4152-901c-46980f5e6e18.png)


# Core Functionality

This test case is intended for verification that the program's basic functionality has not regressed.

### Starting the application
* Remove config.txt 
* Start the application
* The program is now in the IDLE mode. **Check GUI and states**.

### Open a PGN workbook (`File->Open Workbook`).
* Verify that the workbook has been successfully opened.
* In the Chapters view, verify the presence of all chapters.
* Verify the ability to reorder the chapters using the keyboard shortcuts `CTRL-U` and `CTRL-D` as well as with drag-ang-drop.
* Open Studies of all chapters one by one and verify the content.
* Use the chapter arrows in the Study view to navigate to Studies in other chapters.
* Open some games and exercise, verify their content, navigate around using the chapter arrows and game/exercise arrows.
* Use the forward/back arrows in the top right corner to verify the navigation support.


The program is now in the MANUAL REVIEW Mode and in the IDLE Evaluation Mode. **Check GUI and states**.

### Use the context menu to start a Position Evaluation. 
**Check GUI and states** while the evaluation is running.
Click on another move and check that the states have not changed. The evaluation will continue.
Stop the evaluation by clicking on the Evaluation Toggle. 
**Check GUI and states**.

### Use the context menu to start a Line Evaluation. 
**Check GUI and states** while the evaluation is running.
The evaluation should stop once it reaches the end of the line under evaluation. 
**Check GUI and states**.

**Check GUI and states** after the engine made its move and is awaiting user's move.

# Game Mode

Select Play against Computer/Engine from the context menu. While the engine is working out its move, **check GUI and states**. To make it easier, you may want to increase engine's thinking time via `View->Application Options` menu: option `Engine Time per Move / In Game`.

# Training Mode

Refer to the [Training Mode Tests](Training-Mode-Tests) document.

### Close the Workbook

**Check GUI and states**.

# Intra Learning Modes tests

## Manual Review Learning Mode

### Move selection
* Evaluate single move
* Evaluate line
* Interrupt evaluation
* Auto replay
* Interrupt auto-replay
* Start game against computer
* Interrupt evaluation
* Stop game against engine
* Start training

### Editing Moves
* Make a new move
  * Observe that it is added to the Active Line and Workbook views.
* Make a move that already exists in the Workbook
  * Observe that there is no duplicate created and that selections in the Active Line and Workbook views are updated accordingly.

### Save Workbook
- Save New Workbook
- Save after File->Save
- Save after File->Close Workbook
- Save on application closing 

Test the above when the Workbook is dirty and when it is already saved. 

## Training Learning Mode
- Play workbook move
- Play non-workbook move
- Exercise context menu options
- Move training back to another workbook move
- Rollback engine game
- Restart training
- Exit training

## Game Learning Mode
- Stop Game
- Interrupt evaluation


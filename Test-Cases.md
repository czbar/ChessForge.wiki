This document lists operations that need to be checked before each release. The instructions are not strictly worded so that they require a tester familiar with the program. The instructions do not explain every step in detail, in part to avoid the need for editing when minor changes in the GUI occur.

The tester is frequently asked to **check GUI and states**. As a minimum, this means checking the visibility and state of the GUI controls but also includes application timers as well as Learning, Training, Evaluation and Game modes/states. Checking those aspects requires using the debug build of the program and requesting debug data to be written out to a file. That is achieved by selecting Debug -> Dump Timers and States from the main menu.  

The tester should verify the states against the [States and Modes Matrix](https://github.com/czbar/ChessForge/tree/master/Documentation) spreadsheet. 

Here's a screenshot of the current version for convenience.

![image](https://user-images.githubusercontent.com/7270924/188813935-bd4b9daa-842b-4152-901c-46980f5e6e18.png)


# Overall State and Mode Transitions Verification

This test case is intended for verification that the program's basic functionality has not regressed.

### Start Chess Forge application
If it automatically opens the latest workbook, close it.
The program is now in the IDLE learning mode. **Check GUI and states**.

### Open a CHF workbook.
The program is now in the MANUAL REVIEW learning mode and IDLE evaluation mode. **Check GUI and states**.

### Use the context menu to start a position evaluation. 
Check the UI controls while evaluation is running.
Click on another move and check that the states have not change. Evaluation will continue.
Stop evaluation by clicking on the Evaluation Toggle. **Check GUI and states**.

### Use the context menu to start a line evaluation. 
Check the UI controls while evaluation is running.
The evaluation should stop once it reaches the of the line under evaluation. **Check GUI and states**.

### Play a game against the engine

Select Play the Engine menu option.

### Start a Training session
Start a training session by right clicking on an move and selecting Start Training from Here. **Check GUI and states**.

Make a move that is in the Workbook. Verify the "coach's response".
Repeat at least once so that there at least 2 full (yours and engine's) moves made according to the Workbook.

Make a move that is not in the Workbook. Verify that an engine game starts.
Make a few moves.
Check the states.
Click on a game move and request position evaluation.
Click on a game move and request line evaluation.

Roll back game to a user move.
Roll back game to an engine move.

Roll back training to a move before the game started.
Replace your move with the coach's suggestion.

### Exit Training

The program is now in the IDLE learning mode. **Check GUI and states**.

### Close the Workbook

**Check GUI and states**.

# Intra Learning Modes tests

The following test cases are designed to verify detailed operations within each Learning Mode.

## Idle Mode

- Open PGN file
  - 1 game inside
  - 0 games inside
  - multiple games inside   
- Open CHF file
- Generate Bookmarks

## Manual Review Mode

- Move selection
  - Evaluate single move
  - Evaluate line
  - Interrupt evaluation
- Auto replay
  - interrupt auto-replay
- Start game against computer
  - Interrupt evaluation
- Stop game against engine
- Start training

## Training Mode
- Play workbook move
- Play non-workbook move
- Exercise context menu options
- Move training back to another workbook move
- Rollback engine game
- Restart training
- Exit training

## Game Mode
- Stop Game
- Interrupt evaluation

## Save Workbook
- Save New Workbook
- Save after File->Save
- Save after File->Close Workbook
- Save on application closing 

### Variants
- Test all of the above when in a Manual Mode and when in Training mode
- Test when the Workbook is dirty and when it is already saved 

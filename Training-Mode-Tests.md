# General Notes

## Test Execution

All tests must be performed twice. 
1. White is on the move in the starting position.
2. Black is on the move in the starting position.

## Entering the Training Mode

Verify that the Training Mode can be entered by:
1. Selecting `Start Training` from the main menu when in Study, Games or Exercises view. Training should not start if we are in the Games/Exercises view and there are no Games/Exercises.
2. Pressing the `T` key should have the same effect as the above.
3. Right clicking on a move and selecting `Start Training` from the context menu should start Training from the clicked move.
4. Right clicking on a bookmark and selecting `Start Training`.

## Handling of null moves

Null moves are ignored in Training. The 'Coach' should never respond with a null move and no null moves should be offered as options to choose from at any point. 

The Workbook used for testing should contain some null moves to verify the above.

# Behavior while within the Workbook's Content

The starting point of a Training Session is always a move that exists in the Study, Games or Exercises. The following tests verify the behavior of the program while the user responds with the moves from the Workbook.

**Check GUI and states**.

## Make a move that is in the Workbook. Verify the "coach's response".
Repeat at least once so that there are at least 2 full (yours and engine's) moves made according to the Workbook.

# Behavior while outside of the Workbook's Content

Make a move that is not in the Workbook. Verify that an engine game starts.
Make a few moves.
**Check GUI and states**.

## Click on a game move and request position evaluation.
**Check GUI and states** while the evaluation is running.
Click on another move and check that the states have not changed. The evaluation will continue.
Stop the evaluation by clicking on the Evaluation Toggle. 
**Check GUI and states**.

## Click on a game move and request line evaluation.
**Check GUI and states** while the evaluation is running.
The evaluation should stop once it reaches the end of the line under evaluation. 
**Check GUI and states**.

## From the context menu roll back the game to a user move.

**Check GUI and states**.

## From the context menu roll back the game to an engine move.
**Check GUI and states**.

## From the context menu, roll back training to a move before the game started.
**Check GUI and states**.

## Replace your move with the coach's suggestion.
**Check GUI and states**.

# Exit Training


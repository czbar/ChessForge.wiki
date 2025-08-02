# General Notes

All tests must be performed twice. 
1. White is on the move in the starting position.
2. Black is on the move in the starting position.

# Entering the Training Mode

Verify that the Training Mode can be entered by:
1. Selecting `Start Training` from the main menu when in Study, Games or Exercises view. Training should not start if we are in the Games/Exercises view and there are no Games/Exercises.
2. Pressing the `T` key should have the same effect as the above.
3. Right clicking on a move and selecting `Start Training` from the context menu should start Training from the clicked move.
4. Right clicking on a bookmark and selecting `Start Training`.

# Handling of null moves

Null moves are ignored in Training. The 'Coach' should never respond with a null move and no null moves should be offered as options to choose from at any point. 

The Workbook used for testing should contain some null moves to verify the above.

# Behavior while within the Workbook's Content

The starting point of a Training Session is always a move that exists in the Study, Games or Exercises. The following tests verify the behavior of the program while the user responds with the moves from the Workbook.

**Check GUI and states**.

1. Start training from a position at least 3 moves before the end of the Workbook's line. Make sure that the engine' side has alternatives on at least 2 of those moves.
2. When prompted make moves as per the line in the Workbook.
3. Observe that the program reports the responses correctly, including alternatives.
4. Click on any of the alternatives and respond with Workbook moves. 
5. Rollback to a user move above a Workbook move with alternatives and check that the process continues smoothly from that move.
6. When getting to the next move that has alternatives, the program should respond with the next move on the alternatives list.
7. Continue until the end of the line and observe the game against the engine being started.

# Verify Line Auto-Selection Logic

## Training Line Ordering

Each branch of the training variation tree, beginning at the training start node and ending in a leaf node is a Training Line.

Consider the following variation tree: `1.e4 c5 (1...e6 2.d4 d5) 2.Nf3 d6 (2...Nc6 3.Bb5) 3.d4`

The **first** Training Line is the line where the first child of each node is selected. In our example this is: `1.e4 c5 2.Nf3 d6 3.d4` 

The second child of the last fork (at 2.Nf3) defines the **next** line, which is: `1.e4 c5 2.Nf3 Nc6 3.Bb5` 

There is no third child at the last fork, so the **next** line is the one with the second child at the previous fork i.e.:  `1.e4 e6 2.d4 d5`

This is also the **last** Training Line as there are no more children at the 1.e4 fork and no other forks in the tree.

## Training Line Selection Logic

During a Training Session the user will have up to 3 options to request an automatic switch to another training line. Typically, this will take place when the user finished the current line and wants to test the next one. However, the option(s) to change the training will be available at other points as well.

Options to change the training line from the context menu or main menu (under `Training`).

A. `Go to the beginning` - restarts the training at the entry point. The next training line (i.e. the line that follows the current one) will be selected. If the current line is the last one, then the first line will be selected again.
B. `Next Training Line` - if exists, the next training line will be selected. Otherwise, this option will be grayed out.
C. `Previous Training Line` - if exists, the previous training line will be selected. Otherwise, this option will be grayed out.

# Behavior while outside of the Workbook's Content

Make a move that is not in the Workbook. Verify that an engine game starts.
Make a few moves.
**Check GUI and states**.

Once the game has lasted a few moves, try different rollbacks.

Wait fot the engine move to complete.
1. Within the engine game, click on earlier engine move. Check that the program now awaits the user move.
2. Within the engine game, click on earlier user move. Check that the program starts working on the engine's response and the games continues normally.

Repeat the above steps while the engine is thinking.

## Evaluations within Game

1. Click on a game move and request position evaluation. **Check GUI and states** while the evaluation is running.
2. Click on another move and check that the states have not changed. The evaluation will continue.
3. Stop the evaluation by clicking on the Evaluation Toggle. 
4. Click on a game move and request line evaluation. **Check GUI and states** while the evaluation is running.
5. The evaluation should stop once it reaches the end of the line under evaluation. 

**Check GUI and states**.

## Rollbacks within Game

1. From the context menu roll back the game to a user move. **Check GUI and states**.
2. From the context menu roll back the game to an engine move. **Check GUI and states**.
3. From the context menu, roll back training to a move before the game started. **Check GUI and states**.

# Exit Training

1. Select Exit Training from the context menu.
2. Click one of the buttons at the bottom of the screen.
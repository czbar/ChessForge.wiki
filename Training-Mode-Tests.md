# General Notes

In the Training context we refer to the view from which the training was started as the `source`. This can be a Study, a Game, an Exercise. If the training was started from a bookmark, the `source` is the item that the bookmark belongs to.

Whenever we refer to `coach's side`, we mean the non-training side.

Even when not explicitly stated, all tests must be performed twice:
1. When White is to move in the starting position.
2. When Black is to move in the starting position.

# Entering the Training Mode

Verify that the Training Mode can be entered from one of the relevant main menu options, using the corresponding keyboard shortcut or from the move's context menu.
1. Select `From Current Position` in the Training option of the main menu or press the `T` key when in the Study, Games or Exercises view. Training should not start if we are in the Games/Exercises view and there are no Games/Exercises. The training view should open with the main chessboard showing the current position. The moves leading to the position are shown at the top of the view.
2. Select (click) a move in the current view. Right click it and choose `Start Training from Here` in the context menu. The effect should be identical to the above.
3. In the Bookmarks view, right click on a bookmark and select `Start Training`.  The effect should be identical to the above.
4. Select `From Starting Position` in the Training option of the main menu or press the `SHIFT+T` when in the Study, Games or Exercises view. The training view should open with the main chessboard showing the starting position if the Training Side is configured as White, or the position after White's first move if the Training Side is configured as Black. Note the special case when Black is the training side the source view has a choice in the first move. For example, it has 1.e4 and 1.d4 to choose from.
5. Select `Random Lines` in the Training option of the main menu or press the `SHIFT+R` when in the Study, Games or Exercises view. The training view will open with the main chessboard showing a random position from the source.

# Start Training

Verify that after entering the Training Mode the user can make their first move as expected unless no legal move is available.

Test the behavior when beginning:
1. From the starting position (for White and after White's first move).
2. From a random position in the middle of the tree. 
3. At a fork. 
4. At a leaf node at the end of a line.
5. From the checkmating and stalemating move.
6. Immediately before, or at a null move etc.

# Line Selection Labels

Other than when starting a testing session via the `Random Lines` main menu option (or `CTRL+R`), there will be 3 labels shown offering a choice to change to another training line:
1. Next Line.
2. Previous Line.
3. Random Line.

In the `Random Lines` mode only the last one is present.

The exact same options are available from the training's context menu.

When a label is _enabled_, it is shown in blue, and the mouse icon changes to _Hand_ when hovering over the label. 
When a label is _disabled_, it is shown in gray, and the mouse icon does not change when hovering over the label. 

## Standard ("Methodic") Mode

The `Next` and the `Previous` labels are enabled when there is a _next_ or a _previous_ line available, respectively. The `Random` should appear enabled except when there no forks for the "coach's" side in the source variation tree.

Note that the presence of the next or previous line depends on where the training line is currently at. The next/previous line concept applies to the coach's side forks present above the current move in the training line. 

As an example, consider the source where the variation tree begins with 1.e4 e5 followed by a fork 2.Nf3 / 2.d4. If the Black starts training at 1,e4 they will see the `Next` and the `Previous` labels disabled as there only was a single line up to this point. So, to remain within the source's tree, Black must respond with 1...e5. Now Chess Forge will respond with 2.Nf3 at which point we have a fork above the current position (the fork being the 2.Nf3/2.d4 alternative). The `Next` label will become enabled while the `Previous` label remains disabled. When the user presses `Next`, both labels' status will be inverted.

For more details see [Training Line Selection Logic](Training-Line-Selection-Logic).

## Random Lines Mode

The `Next Random Line` should appear enabled except when there no forks for the "coach's" side in the source variation tree.


# Handling of null moves

Null moves are ignored in Training. The 'Coach' should never respond with a null move and no null moves should be offered as options to choose from at any point. 

The Workbook used for testing should contain some null moves so that the above can be verified.

# Training flow within the Workbook's Content

The starting point of a Training Session is always a move that exists in the Study, Games or Exercises. The following tests verify the behavior of the program while the user responds with the moves that are covered in the Workbook.

1. Start training from a position at least 3 moves before the end of the Workbook's line. Make sure that the Workbook/Coach's side has alternatives on at least 2 of those moves.
2. When prompted, make moves from the Workbook.
3. Observe that the program reports the Workbook's (a.k.a. Coach's) responses correctly, including alternatives.
4. Repeat for a few moves down the line.
5. Click on any of the alternatives, observe the change in the GUI and in the position on the main chessboard. 
6. Respond with Workbook moves. 
7. Rollback to a user's move above a Workbook's move with alternatives and check that the process continues smoothly from that move.
8. When getting back down to the next fork, the Workbook/Coach should respond with a different move that it responded with previously. It should be the next child of the parent move. Note that the Workbook/Coach's move selection is deterministic. The moves are NOT selected randomly at any point. 

## Leaving the Workbook's content 

The Training Session will switch to the game mode when either: 
1. The last move in the current training line has been made.
2. The user made a move that is not in the Workbook.

Verify that:
1. In the second case, the user can see a prompt allowing them to go back to the previous move selection by either clicking the provided link or pressing the space bar.
2. The user can go back to the Workbook covered part of training by clicking any move in that area.

# Verify Line Auto-Selection Logic

## Training Line Ordering

Each branch of the training variation tree, beginning at the training start node and ending in a leaf node is a Training Line.

Let's say that we chose to begin our training at the starting position. Consider the following variation tree: `1.e4 c5 (1...e6 2.d4 d5) 2.Nf3 d6 (2...Nc6 3.Bb5) 3.d4`

The **first** Training Line is the line where the first child of each node is selected. In our example this is: `1.e4 c5 2.Nf3 d6 3.d4` 

The second child of the last fork (at 2.Nf3) defines the **next** line, which is: `1.e4 c5 2.Nf3 Nc6 3.Bb5` 

There is no third child at the last fork, so the **next** line is the one with the second child at the previous fork i.e.:  `1.e4 e6 2.d4 d5`

This is also the **last** Training Line as there are no more children at the 1.e4 fork and no other forks in the tree.

## Training Line Selection Logic

During a Training Session the user will have up to 3 options to request an automatic switch to another training line. Typically, this will take place when the user finished the current line and wants to test the next one. However, the option(s) to change the training will be available at other points as well.

Options to change the training line from the context menu or main menu (under `Training`).

1. `Go to the beginning` - restarts the training at the entry point. The next training line (i.e. the line that follows the current one) will be selected. If the current line is the last one, then the first line will be selected again.
2. `Next Training Line` - if available, the next training line will be selected. Otherwise, this option will be grayed out.
3. `Previous Training Line` - if available, the previous training line will be selected. Otherwise, this option will be grayed out.

## Training Line Availability

When is the next/previous training line available (as indicated by the non-grayed state of the corresponding menu item)? The program looks for the next/previous line from the current position in training. It traverses the variation tree upwards to find Workbook fork moves (i.e. Workbook moves with siblings a.k.a. alternatives). 

Note the `upwards` part. So, for example, if we are at the root node/move of the training variation tree there will be no next/previous training lines available. They will only show up once the training went past at least one Workbook fork.

In addition, the next/previous training lines will not be available if we are currently on the last/first training line respectively.

Note that selecting `Go to Beginning` menu option will select the next training line (again identified by traversing the training variation tree upwards). If we are on the last training line, the first one will be selected. 

# Training flow outside the Workbook's Content - Game Mode

Once the Workbook's training line ends, the program switches to the Game Mode. Moves made by the user will be answered by the engine.

Once the game has lasted a few moves, try different rollbacks.

Wait for the engine move to complete.
1. Click on earlier engine move. Check that the program now awaits the user move.
2. Click on earlier user move in the game. Check that the program starts working on the engine's response and the game continues normally.

Repeat the above steps while the engine is thinking.

## Evaluations within Game

1. Click on a game move and request position evaluation.
2. Click on another move and check that the states have not changed. The evaluation will continue.
3. Stop the evaluation by clicking on the Evaluation Toggle. 
4. Click on a game move and request line evaluation.
5. The evaluation should stop once it reaches the end of the line under evaluation. 


## Rollbacks within Game

You can rollback to an earlier move in the game by either left clicking on the move or right clicking on it and making a selection from the context menu.
1. Verify rollback to a user move.
2. Verify rollback to an engine move.

# Exit Training

## Exit via the Context Menu

1. Right click anywhere in the Training area and select `Exit Training` from the context menu.
2. When prompted confirm exit.
3. If the training is in the game mode, the program will ask the user whether to merge the new moves (i.e. the game moves) into the source variation tree.
4. Run the above twice, first choosing `No` and verifying that the source variation tree is unchanged. The second time around choose `Yes` and verify that the moves have been correctly merged.

## Quick Exit

For the user's convenience, the program offers a one click from the Training Session which saves responding to prompts. The one click exit is available by pressing one of the prominent buttons at the bottom of the screen (where the Explorers appear in other contexts).

If the training is currently within the Workbook's scope, there is just one button facilitating an instant exit. If the training reached the Game Mode, there will be 3 buttons:

1. `Do Not Save Session` - exists training without saving.
2. `Merge Session Line to Source` - merges the game line with the source variation tree and exits.
3. `Create Game From Session's Last Line` - Creates a new game in the current chapter from the training game moves. Exits the training session.

# Controls

The following controls relate to the current mode and context of Engine Evaluation:
1. Engine Evaluation **Progress Bar**
1. **Move Label**
1. Engine Evaluation On/Off **Toggle** Image
1. Engine **Lines Text Box**

The following application level timer needs to be put in the correct state for each mode and context:
* **Evaluation Lines Display** 


## Progress Bar
The Progress Bar indicates how much time the engine has been evaluating a move as a percentage of the configured time per move.

## Move Label 
This control displays the move currently under evaluation in the algebraic notation.

## Toggle
The Toggle indicates whether the engine is currently evaluating or not. In some contexts it can be clicked to start or stop the evaluation.

## Lines Text Box
This Text Box displays the lines that are currently being evaluated or have been evaluated most recently. It shares the location in the GUI with the Hints Rich Text Box under the main chessboard. One or the other is always displayed and the context determines which one.

Usually, the Lines Text Box is visible when the application is in the CONTINUOUS or LINE evaluation mode and disabled otherwise. However, when those evaluations are finished, the Box will remain visible until the user changes the move selection or take some other action changing the application state. That way the user gets a chance to ponder over the engine's results.

## Evaluation Line Display Timer
This timer's events invoke processing of the evaluation lines produced by the Engine. Those lines are displayed in the Lines Text Box. 

The Timer is enabled in the CONTINUOUS and LINE modes, and disabled otherwise.

# State and Behavior

The state, visibility and behavior of each control depends on the combination of the Learning Mode, the Evaluation Mode and the Game State.

## MANUAL REVIEW mode

### No evaluation in progress

When there is no evaluation in progress (e.g. upon entering the MANUAL REVIEW mode), all of the above controls are inactive. 
* Progress Bar - `hidden`
* Move Label - `hidden`
* Lines Text Box - `hidden` (however, `visible` if returned from another Evaluation mode and move selection has not changed yet)
* Toggle - `visible in the OFF state`.

* Evaluation Lines Display  - `disabled`

### Continuous Evaluation

The user can request a continuous evaluation by selecting Position Evaluation from the context menu, or clicking the Toggle.
* Progress Bar - `hidden` (there is no time limit per move in this mode)
* Move Label - `visible`
* Lines Text Box - `visible`
* Toggle - `visible in the ON state`.

* Evaluation Lines Display  - `enabled`

The user can return to the "No evaluation in progress" by clicking on the toggle, selecting Line Evaluation or transitioning to another Learning Mode (Training or Game).

### Line Evaluation
The user can request a continuous evaluation by selecting Line Evaluation from the context menu.
* Progress Bar - `visible` 
* Move Label - `visible`
* Lines Text Box - `visible`
* Toggle - `visible in the ON state`.

* Evaluation Lines Display  - `enabled`


## TRAINING mode

Note, if the training session progresses to a game with the engine, see the Game Mode section. 

Just like in the MANUAL REVIEW, the user can request evaluation of a move or a line and the controls will show and behave in the same way (see subsection below).  

### No evaluation in progress

All of the controls are hidden, including the Toggle. 
* Progress Bar - `hidden`
* Move Label - `hidden`
* Lines Text Box - `hidden` (however, `visible` if returned from another Evaluation mode and move selection has not changed yet)
* Toggle - `hidden`.

* Evaluation Lines Display  - `disabled`

### Continuous Evaluation

The user can request a continuous evaluation by selecting Position Evaluation from the context menu.
* Progress Bar - `hidden` (there is no time limit per move in this mode)
* Move Label - `visible`
* Lines Text Box - `visible`
* Toggle - `visible in the ON state`.

* Evaluation Lines Display  - `enabled`

The user can return to the "No evaluation in progress" by clicking on the toggle, selecting Line Evaluation or transitioning to another Learning Mode (Manual Review or Game).

### Line Evaluation
The user can request a continuous evaluation by selecting Line Evaluation from the context menu.
* Progress Bar - `visible` 
* Move Label - `visible`
* Lines Text Box - `visible`
* Toggle - `visible in the ON state`.

* Evaluation Lines Display  - `enabled`

## GAME mode
In the GAME mode the Evaluation mode will switch between ENGINE GAME, when the engine is working out its move, and IDLE when it is the user's turn.  

### Awaiting user's move

* Progress Bar - `hidden`
* Move Label - `hidden` (the Hints box shows the latest move instead)
* Lines Text Box - `hidden` (behind the Hints Box)
* Toggle - `hidden`

* Evaluation Lines Display  - `disabled`


### Engine thinking
* Progress Bar - `visible` 
* Move Label - `hidden` (the Hints box shows the latest move instead)
* Lines Text Box - `hidden`
* Toggle - `hidden`.

* Evaluation Lines Display  - `disabled`




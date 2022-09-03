# Modes
The following are the Engine Evaluation modes:
* IDLE
* LINE
* CONTINUOUS
* GAME

## IDLE 
The engine is not performing any evaluations. There are no pending requests. During a game, the engine will enter the IDLE mode while waiting for the user's move.

## CONTINUOUS 
The engine is a evaluating an individual move with no time limit. It will continue evaluating until the application sends the `Stop` command. 

## LINE
A sequence of moves, a.k.a. a Line, is being evaluated.  The engine evaluates the Line’s moves automatically one after another until it reaches the end of the Line or is stopped.
 
In this mode, the Engine has a limited, configurable amount of time per ply a.k.a. half-move. 

## GAME
The engine is engaged in a game against the user and is currently working out its move. The game can be played in the context of  **Manual Review** or during a **Training Session**.

# Contexts
The **Line** mode and the **Continuous** mode can be applied in the context of:
1. **Manual Review**:  `LearningMode == MANUAL_REVIEW` 
1. **Training Session**, or during a game entered from a Training Session:  `LearningMode == TRAINING` or `LearningMode == Game and TrainingMode == IsInProgress`.

The **Game** mode is applied, when the engine is working out its response during a game against the user regardless whether the game was started in the Manual Review or during a Training session `LearningMode == GAME` or LearningMode == Game and `TrainingMode == IsInProgress`.


When the user chooses to start training, Chess Forge enters the TRAINING learning mode. It remains in this mode until the user exits it or the user made a move not found on the Workbook thus triggering the start of a game against the engine.

Note that for the user, the switch to the engine game, while in TRAINING mode, is smooth and the user still considers themselves to be in a training session. However, internally, the application leaves the TRAINING mode and switches to the GAME learning mode. 

Here, we are focusing on the TRAINING mode only. In this mode there is no engine activity and the program's operations are based on comparing user's moves against the Workbook and replying accordingly.

## Starting the Training session.

The training session always starts in a position selected by the user. The program enters the `Await User Move` state.

## User's Move

Once the user makes the move, an appropriate flag is raised and the `Check for User Move` timer is enabled. On its first event, the timer's event handler will advance the program to the `Await Workbook Response` state. The `Check for User Move` timer will be disabled. 

## Workbook's Move

The program compares the user move against the content of the Workbook.
1. If the user's move was not found in the Workbook, it will transition from the TRAINING to the GAME state. 
2. If the user's move was found in the Workbook, it will report whether it was the only move or if there were alternatives. 

In the second case, the program remains in the TRAINING mode. A `Request Workbook Move` timer is started. On the first event for the timer, the program will make a move in response, randomly choosing an option if there is more than one move in the Workbook to choose from.  
 
A flag is raised indicating completion of the Workbook response and the `Check for Workbook Response` timer is now enabled. It is set to relatively slow interval so that there is a fraction of second delay in response to improve the user's experience.

The timer will find the flag raised on its very first event, it will call a method to display the move, appropriate comments and disable the timer.


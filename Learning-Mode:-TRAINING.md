When the user chooses to start training, Chess Forge enters the TRAINING learning mode. It remains in this mode until the user exits it or the user made a move not found on the Workbook thus triggering the start of a game against the engine.

Note that for the user, the switch to the engine game, while in TRAINING mode, is smooth and the user still considers themselves to be in a training session. However, internally, the application leaves the TRAINING mode and switches to the GAME learning mode. 

Here, we are focusing on the TRAINING mode only. In this mode there is no engine activity and the program's operations are based on comparing user's moves against the Workbook and replying accordingly.

## Starting the Training session.

The training session always starts in a position selected by the user. The program enters the `Await User Move` state and starts the `Check for User Move` timer.

Once the user makes the move, an appropriate flag is raised, and timer's event moves the program to the `Await Workbook Response` state. The `Check for User Move` timer is disabled and the `Check for Workbook Response` timer is enabled.  

The program compares the user move against the content of the Workbook.
1. If the user's move was not found in the Workbook, it will transition from the TRAINING to the GAME state. 
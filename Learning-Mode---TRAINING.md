When the user chooses to start training, Chess Forge enters the **TRAINING** learning mode. It remains in this mode until the user exits it or the user made a move not found in the Workbook thus triggering the start of a game against the engine.

Note that for the user, the switch to the engine game, while in **TRAINING** mode, is smooth and the user still considers themselves to be in a training session. However, internally, the application leaves the TRAINING mode and switches to the GAME learning mode. 

Here, we are focusing on the **TRAINING** mode only. In this mode there is no engine activity, except when the user chooses to run evaluations before making their move (see [Evaluation Modes](Engine-Evaluation-Modes-and-Contexts)). The program's operations are based on comparing user's moves against the Workbook and replying accordingly.

### Training States and Timers

The following Training states and timers are applicable in the Training mode and will be described in detail in the sections below"

#### States

* `Await User Move` - the program is awaiting a move from the user.
* `User Move Completed` - the user has made their move and the indicator flag has been raised.
* `Await Workbook Response` - the user has completed their move and the program now polling for the flag indicating that the Workbook prepared a response.

#### Timers

* `Check for User Move` - polls for the change of state to User Move Completed.
* `Request Workbook Response` - a single event timer to trigger a Workbook response on a new thread.
* `Check for Workbook Response` - a single event timer to trigger the Workbook move processing on a new thread. 


## Starting the Training session.

The training session always starts in a position selected by the user. The program enters the `Await User Move` state.

## User's Move

Once the user has made their move, an appropriate flag is raised and the `Check for User Move` timer is enabled. On its first event, the timer's event handler will advance the program to the `Await Workbook Response` state. The `Check for User Move` timer will be disabled. 

## Workbook's Response

The program compares the user move against the content of the Workbook.
1. If the user's move was not found in the Workbook, it will transition from the **TRAINING** to the **GAME** state. 
2. If the user's move was found in the Workbook, it will report whether it was the only move or if there were alternatives. 

In the second case, the program remains in the **TRAINING** mode. A `Request Workbook Move` timer is started. On the first event for the timer, the program will prepare a move in response, randomly choosing an option if there is more than one move in the Workbook to choose from.  

Then, the program will raise a `IsTrainingWorkbookMoveMade` flag and start the `Check for Workbook Response` timer. Since the Workbook response is figured out practically instantly, the timer's interval is deliberately set to a relatively large value so that there is a fraction of a second delay in response, in order to improve the user's experience.

On the first event for the timer, the move will be made on the chessboard in the GUI and other UI elements will be updated. The timer will be stopped.

At this point, it is the user's turn, so Training state is set to `Await User Move` and the `Check for User Move` timer is started.



During the game or line evaluation, Chess Forge can perform "bad move" detection. The program looks for moves after which evaluation of the position of the player making the move substantially deteriorates. Depending on the size of the deterioration and its context (the absolute value of the evaluation at that point), the move may be considered as an error or a blunder.

The parameters of the detection can be edited in the `Bad Move Detection` dialog:

<img src="https://github.com/czbar/ChessForge/assets/110824781/66b8a1ee-c170-4c1f-a57a-83dac70666cc" Width=250 />

<img src="https://github.com/czbar/ChessForge/assets/7270924/18a324ba-d65e-4b35-9741-2a9351e48ea5" Width=320 />

&nbsp;

* `Evaluation Drop` is the deterioration of the evaluation, in centipawns, that will trigger the detection. For example, if this value is 200 centipawns (i.e., 2 pawns) and after the move the player's position evaluation drops by 2 or more (e.g. from 2.5 to 0.4 for White or from -2.5 to -0.4 for Black),
the move will be considered a blunder. If it drops between 1 or 2, the move will be considered a mistake.
&nbsp;

* `No Detection Beyond` is the threshold, in centipawns, beyond which the above logic will be ignored. For example, if this value is 500 centipawns (i.e., 5 pawns) and after the move the player's position evaluation drops by 2 or more (e.g. from 10 to 6 for White or from -10 to -6 for Black), the detection will not be triggered. This is to prevent unnecessary detections where despite the drop in evaluation, the position remains clearly winning (or losing).

When the program detects a mistake or a blunder, it will indicate it with a single or double question mark, respectively, and will include the move that it considered best in the position.

<img src="https://github.com/czbar/ChessForge/assets/110824781/97031e70-cca2-47e3-866d-9f4fa0c8adfa" Width=600 />
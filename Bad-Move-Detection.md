During the game or line evaluation, Chess Forge can perform "bad move" detection. The program looks for moves after which evaluation of the position of the player making the move substantially deteriorates. Depending on the size of the deterioration and its context (the absolute value of the evaluation at that point), the move may be considered as an error or a blunder.

The parameters of the detection can be edited in the `Bad Move Detection` dialog:

<img src="https://github.com/czbar/ChessForge/assets/7270924/d093e952-dd7a-4578-9fc2-a0e97244bd1b" Width=200 />

<img src="https://github.com/czbar/ChessForge/assets/7270924/75d46153-3730-49df-9239-eb15ec3d52db" Width=330 />

&nbsp;

* `Evaluation Drop` is the deterioration of the evaluation, in centipawns, that will trigger the detection. For example, if this value is 200 centipawns (i.e., 2 pawns) and after the move the player's position evaluation drops by 2 or more (e.g. from 2.5 to 0.4 for White or from -2.5 to -0.4 for Black),
the move will be considered a blunder. If it drops between 1 or 2, the move will be considered a mistake.
&nbsp;

* `No Detection Beyond` is the threshold, in centipawns, beyond which the above logic will be ignored. For example, if this value is 500 centipawns (i.e., 5 pawns) and after the move the player's position evaluation drops by 2 or more (e.g. from 10 to 6 for White or from -10 to -6 for Black), the detection will not be triggered. This is to prevent unnecessary detections where despite the drop in evaluation, the position remains clearly winning (or losing).

* The detection will only be performed if the `Enable Detection` box is checked.

When the program detects a mistake or a blunder, it will indicate it with a single or double question mark, respectively, and will report the move that it considered best in the position.

<img src="https://github.com/czbar/ChessForge/assets/7270924/07b8c49e-f05b-43fd-9eee-9ce37963486f" Width=600 />


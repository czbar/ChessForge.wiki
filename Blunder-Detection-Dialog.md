During game or line evaluation, Chess Forge can perform blunder detection. The program looks for moves after which evaluation of the position of the player making the move substantially deteriorates.

The parameters of the detection can be edited in the Blunder Detection dialog (`View->Blunder Detection...` from the main menu).

![image](https://github.com/czbar/ChessForge/assets/7270924/1ba48ba8-6b7c-4ea3-80eb-2c984c7a2d50)

* `Evaluation Drop` is the deterioration of the evaluation, in centipawns, that will trigger the detection. For example, if this value is 200 centipawns (i.e., 2 pawns) and after the move the White player's position evaluation drops from 2.5 to 0.4 (or from -2.5 to -0.4 for Black), the move will be considered a blunder. 
* `No Detection Beyond` is the threshold, in centipawns, beyond which the above logic will be ignored. For example, if this value is 500 centipawns (i.e., 5 pawns) and after the move the White player's position evaluation drops from 10 to 6 (or from -10 to -6 for Black), the detection will not be triggered. This is to prevent unnecessary detections where despite the drop in evaluation, the position remains clearly winning (or losing).

When the program detects a blunder, it will indicate it with a red double question mark.

![image](https://github.com/czbar/ChessForge/assets/7270924/1f50c27e-17a3-4a9c-8903-276c39809530)


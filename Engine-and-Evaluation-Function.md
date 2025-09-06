## Engine

The distribution package of Chess Forge by default installs the Stockfish engine. If desired, the user can [connect Chess Forge to another engine](Analysis-Engine).

In the Study, Games and Exercises views, you can turn on the engine analysis by clicking the `Engine` On/Off toggle (red below). 

<img src="https://github.com/user-attachments/assets/bf789560-afba-4514-a108-6956da141e4b" Width=800 />
&nbsp;

The engine returns a number of top lines for the side on the move (green above) as specified in `Engine Options` dialog (green below). It also displays the `Evaluation Bar` (dark blue above), a visual representation of the position's evaluation. In the corner of the side with an advantage, the numeric representation of the evaluation rounded to one decimal place is also shown (light blue above). In our example, Black is on the move and the best continuation results in -0.48 (slight advantage for Black) so the system displays 0.5 on the top of the evaluation bar (representing Black's side).

<img src="https://github.com/user-attachments/assets/1eb762ef-8486-40fe-9a4e-2e35773a4c47" Width=500 />

&nbsp;

### Paste Engine Lines Dialog

You can copy the engine lines into study, game or exercise. Select the relevant position (red below) and right-click over the Engine Lines window (green below) to open the `Paste Engine Lines` dialog box (blue below):

<img src="https://github.com/user-attachments/assets/11d7f74d-4d8a-44fe-964d-6460551c272a" Width=800 />

&nbsp;

Select the lines you want to copy using the tick boxes on the left-hand side (purple above), then press the `OK` button (orange above)
The lines will be pasted (added as variation) to the view (green below). Each line will be prefixed with the name of the engine that is being used.  

<img src="https://github.com/user-attachments/assets/8668b0eb-d0de-47f4-ab38-dbd0e5aa6f87" Width=800 />   

&nbsp;

Note that a double click, instead of a right-click will immediately paste the top engine line, skipping the line selection dialog.

## Evaluation

In any position selected in the Study, Games or Exercise view (red below), you can choose from the Right Click Menu two functions:

<img src="https://github.com/user-attachments/assets/6c59738c-69e8-4e97-b8c1-d28f6c06893d" Width=800 />

&nbsp;

### Evaluate Position

`Evaluation Position` (green above) will populate the `Ev` column of the Scoresheet for the current move (green below):

<img src="https://github.com/user-attachments/assets/8be51ffe-b40f-4884-8206-d74367ac0cbd" Width=250 />

### Evaluate Line

`Evaluation Line` (blue above) will populate the `Ev` column for all moves starting from the current one (blue below):

<img src="https://github.com/user-attachments/assets/4294f8a7-18d4-4596-b694-dc67b97f3ac3" Width=250 />

### Bad Move Detection

In Game view only, if any evaluated move in the main line significantly worsens the position for the side to move, the system will flag it as a mistake `?` or blunder using `??` (red below), and indicate the best move in that position (green below):

<img src="https://github.com/user-attachments/assets/85c73511-6b9a-4e08-9303-9753239b4a40" Width=500 />

&nbsp;

The thresholds for bad moves are set up in the `View `menu under `Bad Move Detection` option (red below):

<img src="https://github.com/user-attachments/assets/b0bdebec-d804-4d92-9b26-d09f1d36af44" Width=200 />
<img src="https://github.com/user-attachments/assets/33b8a753-41d6-492a-bebd-78e09c49d45a" Width=300 />

&nbsp;

Populate the relevant options:

**Blunder (green above):**
* Evaluation Drop - the threshold for an evaluation drop. If the `Evaluation Drop` is set to 200, any move with a drop of over 200 centipawns will be flagged as a blunder. For example, if Black is to move and the evaluation changes from +2 to +4.01 after their move, that is a change of 201 centipawns and consequently will be marked as a blunder

* No Detection Beyond - the threshold of the evaluation level, beyond which blunders are not flagged even if the `Evaluation Drop` is exceeded. For example, if the `Evaluation Drop` is set to 200 and the detection threshold to 300, a Black move that changes the position from -500 to -301 will not be marked as a blunder. This is because the evaluation dropped by 201 (beyond the `Evaluation Drop` of 200), but the position is still clearly won for Black since -301 is beyond the detection threshold of 300.

**Mistake (blue above):**
* Evaluation Drop - the threshold for an evaluation drop. If the Evaluation Drop is set to 150, any move with a drop of 150 centipawns or more will be flagged as a mistake. For example, if Black is to move and the evaluation changes from +2 to +3.5 after their move, that is a change of 150 centipawns and consequently will be marked as a mistake

* No Detection Beyond - the threshold of the evaluation level, beyond which mistakes are not flagged even if the `Evaluation Drop` is exceeded. For example, if the `Evaluation Drop` is set to 100 and the detection threshold to 250, a Black move that changes the position from -350 to -251 will not be marked as a mistake. This is because the evaluation dropped by 101 (beyond the `Evaluation Drop` of 100), but the position is still clearly better for Black since -251 is beyond the detection threshold of 250.

In the Exercises view (green below) position evaluation is also available but only in the `Engine Lines` box (orange below) after turning the `Engine` on (red below):

<img src="https://github.com/czbar/ChessForge/assets/110824781/08ee9aee-09b8-4af9-a809-27928285e843" Width=800 />

### Deleting Evaluation

To delete evaluations run `Delete Engine Evaluations` function (red below):

<img src="https://github.com/czbar/ChessForge/assets/110824781/8a9ae59d-a5ce-4cd8-beba-33c0bebd272c" Width=950 />

&nbsp;

Populate the required options:

**Current View** - if selected, the system will delete all evaluations in the current view. For example, if we run Delete Engine Evaluations while viewing Study Tree, the system will delete all evaluations in that study (green below)

<img src="https://github.com/czbar/ChessForge/assets/110824781/6c2e27f2-aee5-45a0-b99d-f465f37ef629" Width=400 />

&nbsp;

**Current Chapter** - if selected, the system will delete all evaluations in the current chapter. User can decide if evaluations are to be deleted only in the chapter study, all chapter games or all chapter exercises (blue below):

<img src="https://github.com/czbar/ChessForge/assets/110824781/77c82eff-3641-46ed-a451-dffe2b3daf72" Width=400 />

**Entire Workbook** - if selected system will delete all evaluations in the workbook. User can decide if evaluations are to be deleted only in all studies, all games or, all exercises (purple below):

<img src="https://github.com/czbar/ChessForge/assets/110824781/eac37f8e-0949-4f4f-8cc6-39750b1bc63b" Width=400 />

&nbsp;

System will delete all evaluations in the selected `Scope` and `Item Type`. In our example, we had the main variation evaluated in the Study (orange above), and now the evaluations are gone (orange below):

<img src="https://github.com/czbar/ChessForge/assets/110824781/a3910d5e-178d-484f-9639-95280f4ba463" Width=800 />

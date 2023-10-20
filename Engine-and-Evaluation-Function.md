The distribution package of Chess Forge by default installs the Stockfish engine. If desired, the user can [connect Chess Forge to another engine](Connecting-Chess-Forge-to-Engine).

In the Study, Games and Exercises views, you can turn on the engine analysis by clicking the `Engine` On/Off button (green below). 
<img src="https://github.com/czbar/ChessForge/assets/110824781/4a6f45d7-4c9f-4431-b2bb-4123e40fae14" Width=1000 />
&nbsp;

The engine returns a number of top lines for the side on the move as specified in `Engine Options` (red above and below). It also displays the `Evaluation Bar` (dark blue above), a visual representation of the position's evaluation. In the corner of the side with an advantage, the numeric representation of the evaluation rounded to one decimal place is also shown (light blue above). In our example, Black is on the move and the best continuation results in -0.68 (slight advantage for Black) so the system displays 0.7 on the top of the evaluation bar (representing Black's side).

<img src="https://github.com/czbar/ChessForge/assets/110824781/84f315d2-5595-4804-a645-091b27e101c8" Width=500 />

&nbsp;

In any position selected in the Study or Games view (red below), you can choose from the Right Click Menu functions to `Evaluate Position` (green below) or `Evaluate Line` (blue below).

<img src="https://github.com/czbar/ChessForge/assets/110824781/4b73c9ee-352b-4d15-af54-601d305b5d12" Width=1000 />

&nbsp;

This will populate the `Ev` column of the Scoresheet for the current move (green below) or, in the case of the line evaluation, for all moves starting from the current one (blue below):

<img src="https://github.com/czbar/ChessForge/assets/110824781/1ae055fa-4911-422d-8dba-958a61c56426" Width=600 />

&nbsp;

If any of the evaluated moves in the game significantly worsened the position for the side on the move, the system will flag that move as a blunder with 2 red question marks (red below). This is only available in Game view. For the details on how to set up the thresholds for blunders see [Blunder Detection](Blunder-Detection):

<img src="https://github.com/czbar/ChessForge/assets/110824781/b3e09ca8-d7ee-4ddd-8914-4d24d5632c11" Width=800 />

&nbsp;

In the Exercises view (green below) position evaluation is also available but only in the `Engine Lines` box (orange below) after turning the `Engine` on (red below):

<img src="https://github.com/czbar/ChessForge/assets/110824781/08ee9aee-09b8-4af9-a809-27928285e843" Width=800 />

### Deleting Engine Evaluations

To delete evaluations run `Delete Engine Evaluations` function (red below):

<img src="https://github.com/czbar/ChessForge/assets/110824781/d36cbb59-c1a3-4271-b2a3-fc4cef596280" Width=900 />

&nbsp;

Populate the required options:

**Current View** - if selected, the system will be deleting all evaluations in the current view. For example, if we run Delete Engine Evaluations while viewing Study Tree, the system will delete all evaluations in that study (green below)

<img src="https://github.com/czbar/ChessForge/assets/110824781/6c2e27f2-aee5-45a0-b99d-f465f37ef629" Width=400 />

&nbsp;

**Current Chapter** - if selected, the system will be deleting all evaluations in the current chapter. User can decide if evaluations are to be deleted only in chapter study, all chapter games or all chapter exercises (blue below):

<img src="https://github.com/czbar/ChessForge/assets/110824781/77c82eff-3641-46ed-a451-dffe2b3daf72" Width=400 />

**Entire Workbook** - if selected system will be deleting all evaluations in the workbook. User can decide if evaluations are to be deleted only in all studies, all games or all exercises (purple below):

<img src="https://github.com/czbar/ChessForge/assets/110824781/eac37f8e-0949-4f4f-8cc6-39750b1bc63b" Width=400 />

&nbsp;

System will delete all comments in the selected `Scope` and `Item Type`. In our example we had 2 comments in Game 9 (orange above) and now we do not have any (orange below):

<img src="https://github.com/czbar/ChessForge/assets/110824781/7fd41d64-e89f-42d6-a2c9-9f832cf8f704" Width=900 />

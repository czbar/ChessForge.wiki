The distribution package of Chess Forge by default installs the Stockfish engine. If desired, the user can [connect Chess Forge to another engine](Connecting-Chess-Forge-to-Engine).

In the Study, Games and Exercises views, you can turn on the engine analysis by clicking the `Engine` On/Off button (green below). 
<img src="https://github.com/czbar/ChessForge/assets/110824781/4a6f45d7-4c9f-4431-b2bb-4123e40fae14" Width=1000 />
&nbsp;

The engine returns a number of top lines for the side on the move as specified in `Engine Options` (red above and below). It also displays the `Evaluation Bar` (dark blue above), a visual representation of the position's evaluation. In the corner of the side with an advantage, the numeric representation of the evaluation rounded to one decimal place is also shown (light blue above). In our example, Black is on the move and the best continuation results in -0.68 (slight advantage for Black) so the system displays 0.7 on the top of the evaluation bar (representing Black's side).

<img src="https://github.com/czbar/ChessForge/assets/110824781/84f315d2-5595-4804-a645-091b27e101c8" Width=400 />

&nbsp;

In any position selected in the Study or Games view (red below), you can choose from the Right Click Menu functions to `Evaluate Position` (green below) or `Evaluate Line` (blue below).

<img src="https://github.com/czbar/ChessForge/assets/110824781/4b73c9ee-352b-4d15-af54-601d305b5d12" Width=1000 />

&nbsp;

This will populate the `Ev` column of the Scoresheet for the current move (green below) or, in the case of the line evaluation, for all moves starting from the current one (blue below):

<img src="https://github.com/czbar/ChessForge/assets/110824781/1ae055fa-4911-422d-8dba-958a61c56426" Width=600 />

&nbsp;

If any of the evaluated moves in the game significantly worsened the position for the side on the move, the system will flag that move as a blunder with 2 red question marks (red below). For the details on how to set up the thresholds for blunders see [Blunder Detection](Blunder-Detection):

![image](https://github.com/czbar/ChessForge/assets/110824781/b88a02fd-728c-45d6-b9d8-2faf92e29b07)

![image](https://github.com/czbar/ChessForge/assets/110824781/b3e09ca8-d7ee-4ddd-8914-4d24d5632c11)

In the Exercises view (green below) position evaluation is also available but only in the `Engine Lines` box (orange below) after turning the `Engine` on (red below):

<img src="https://github.com/czbar/ChessForge/assets/110824781/08ee9aee-09b8-4af9-a809-27928285e843" Width=800 />




You can import the following into Chess Forge:
* Chapters
* Games
* Exercises

## Importing Chapters

You can add a chapter to your workbook from another Chess Forge workbook by using the right-click context menu (red below) and selecting `Import Chapter` (green below):

<img src="https://github.com/user-attachments/assets/10d1215a-ce8d-49d3-9cfb-80c72fcf2273" Width=275 />

&nbsp;

In the `Open` dialog, select the Chess Forge Workbook (green below) from which you want to import a chapter and press the `OK` button (red below):

<img src="https://github.com/user-attachments/assets/6c9ec2f2-6836-45fe-b9dd-0fb0c7728655" Width=550 />

&nbsp;

In the `Chapters` dialog, use the checkboxes to select the chapters you want to import (green below) and press the `OK` button (red below):

<img src="https://github.com/user-attachments/assets/c18a5749-93ac-4896-b022-50964c0e56c6" Width=500 />

&nbsp;

In our example, we had a workbook _Unconventional Openings_ with Chapter 1 about _Fried Liver Attack_ (blue above and below) and we imported four chapters from the _Kangaroo Defense_ workbook (green above). Our chapter list now shows the four newly imported chapters (green below):

<img src="https://github.com/user-attachments/assets/ff4a85b2-3a40-4d3d-897e-e787f718aeb4" Width=250 />

&nbsp;

## Importing Games

You can add games to Chess Forge from external sources by:
* importing games from an external PGN file
* downloading games from the Lichess Top Master Games list
* downloading games of a specific player from Lichess or Chess.com

### Importing Games from an External PGN File

Go to `Chapters` list (dark green below), select the `Games` line of the relevant chapter (red below), and from the right-click context menu, choose `Import Games from PGN` (dark blue below). Alternatively, open the `Games` view (light green below), right-click anywhere in the view (orange below), and select `Game > Import Games from PGN` (light blue below):

<img src="https://github.com/user-attachments/assets/2ea77280-4d09-4b3b-b5c6-8070ac66e9ee" Width=325 />
   <img src="https://github.com/user-attachments/assets/16de28c9-9b9d-41ac-8e8d-e9cc794a9795" Width=475 />

&nbsp;
   
In the dialog, select the PGN file containing your games (green below) and click `Open` (red below):

<img src="https://github.com/user-attachments/assets/49df9cc2-44ae-4634-bbf8-75c731e185b5" Width=650 />

&nbsp;
   
Select the games to import using the checkboxes on the left side of the window (green below), then click `OK` (red below):

<img src="https://github.com/user-attachments/assets/72dd451a-4152-4f77-8103-7c2b1b9b5f12" Width=750 />

&nbsp;

Select the Chapter to import the selected games into (blue below) or choose Create New Chapter (green below), then click `OK` (red below). By default, the system suggests the current chapter from which the `Import Games from PGN` function was run, but this can be modified if required here.

<img src="https://github.com/user-attachments/assets/dd88dea2-cf03-495f-ab0c-a3bab9424a77" Width=400 />

&nbsp;

In our example, we selected Chapter 2 (blue above). All selected games are imported (green below):

<img src="https://github.com/user-attachments/assets/c3c7dee5-a4fa-4c75-b927-48682d8c4658" Width=500 />

### Downloading Games from the Lichess Top Master Games List

To use this option, ensure that `Explorers` are enabled (red below), which makes the `Top Games` box visible (orange below):

<img src="https://github.com/user-attachments/assets/e3c5162a-ed4b-435c-83ec-5561c6d913d8" Width=1000 />

&nbsp;

Click the game you want to download (green above) to open the `Game Preview` dialog. The program automatically retrieves the top games and starts replaying the selected one (yellow below). By default, the replay speed is Medium, however you can adjust it if desired (green below). You can pause the replay and navigate through the game at your own pace using the arrows below the chessboard (blue below). You can use the `Top Games` list (purple below) to select any of the 15 games provided by Lichess. Once the desired game is selected, click the `Import into Chapter` button (red below) to import it into your Chess Forge workbook. You can then either view the downloaded game in the `Game` view or return to the `Study` from which you opened the Game Preview window (orange below):

<img src="https://github.com/user-attachments/assets/01d4c0d6-7fac-40da-aaf4-4bd7d3df4e6b" Width=650 />

&nbsp;

The game is downloaded into the chapter from which you opened the Game Preview window (green below) and a reference to that game is added to the Study at the move from which you opened the Game Preview window (red below):

<img src="https://github.com/user-attachments/assets/77e485d0-bdd0-4bca-8e2b-38c3cb12aa50" Width=445 />
<img src="https://github.com/user-attachments/assets/a8916ddf-6f7a-4662-941b-6c2b48743268" Width=445 />

&nbsp;

### Downloading Games of a player from Lichess or Chess.com

From the Tools menu (green below), select `Download Games from Web Site` (red below):

<img src="https://github.com/user-attachments/assets/8dda661e-5071-416c-a779-63e6c227117c" Width=300 />

&nbsp;

Specify the filter options and click the `Download` button (purple below):

<img src="https://github.com/user-attachments/assets/b62579b6-f6a9-4044-a2ff-8e665e494c69" Width=450 />

&nbsp;

* **Site** - drop-down list to select the platform: _lichess.org_ or _chess.com_ (green above)
* **User** - the user name of the player on the selected platform (red above)
* **Max Games** - the maximum number of games Chess Forge will return, maybe fewer if fewer games meet the criteria (blue above)
* **Most Recent Games** - if checked, the system downloads the most recent games (yellow above), regardless of the dates they were played
* **Date Range** - editable only if `Most Recent Games` is not checked; specifies the date range of the games to download (dark purple above)
* **Dates in UTC** - if checked, the `Start Date` and `End Date` are treated as Coordinated Universal Time (UTC) dates rather than your local time (light purple above)
* **Timeout (s)** - _only applicable to lichess.org_; determines how many seconds the program will wait for the web site to respond. If a large number of games were requested the communication with the server may timeout in which case the user has an option to increase this value. The default is 100 seconds, and the minimum value is 5 seconds.

In the `Downloaded Games` window, deselect any games you do not want to download (green below) and press `OK` (red below):

<img src="https://github.com/user-attachments/assets/5925788f-69c1-4dba-9a81-3ea5be277591" Width=600 />

&nbsp;

In the `Save Downloaded Games` dialog choose how you want to save your games:

<img src="https://github.com/user-attachments/assets/300009ce-bf73-4e9f-ac96-0469579e39f1" Width=350 />

&nbsp;

* `Save to a New Workbook` - select this option to create a new workbook and save the games there. If unchecked, the games will be added to the currently open workbook (green above).
* Select one of the radio buttons:
     * `Create Repertoire Chapters` - divides downloaded games into those played with White and those played with Black by the player. Two new chapters will be created: one for the White games and one for the Black games. In addition to saving the games, each chapter includes a Study Tree populated with the combined games and displays the moves as a branching tree, up to the move specified in the `Trim Study Tree after Move` box (red above).  This is particularly useful for analyzing a player's opening repertoire.
     * `Save Games to a new Chapter` - creates a new chapter and saves the downloaded games there.
     * `Append Games to the current Chapter` - adds the downloaded games to the current chapter.


## Importing Exercises

You can add exercises to Chess Forge from external sources by importing them from an external PGN file. To do this go to `Chapters` list (dark green below), select the Exercises line of the relevant chapter (red below), and from the right-click context menu choose `Import Exercises from PGN` (dark blue below). Alternatively, open the Exercises view (light green below), right-click anywhere in the view (orange below), and select `Exercise` > `Import Exercises from PGN` (light blue below):

<img src="https://github.com/user-attachments/assets/79deb947-b55c-4225-90fc-8ad146d21e7a" Width=351 />
   <img src="https://github.com/user-attachments/assets/87a2eaca-68df-40a7-a80d-3cf8bb7487fa" Width=475 />

&nbsp;
   
In the dialog, select the PGN file containing your exercises (green below) and click Open (red below):

<img src="https://github.com/user-attachments/assets/fb9c91e5-0b47-4f8a-969d-42d41f030310" Width=650 />

&nbsp;

Select the exercises to import using the checkboxes on the left side of the window (green below), then click `OK` (red below):

<img src="https://github.com/user-attachments/assets/07e7a626-981a-42ed-a453-5101ed6c3e8c" Width=750 />

&nbsp;

Select the Chapter to import the selected exercises into or choose Create New Chapter (green below), then click `OK` (red below). By default, the system suggests the current chapter from which the `Import Exercises from PGN` function was run (blue below), but this can be modified if required here.

<img src="https://github.com/user-attachments/assets/29ecc976-de97-427e-8f7c-dfb3843fb6da" Width=400 />

&nbsp;

In our example, we selected Chapter 2 (blue above). All three selected exercises are imported (green below):

<img src="https://github.com/user-attachments/assets/6d917465-6274-47be-862c-961a0be23593" Width=350 />

&nbsp;

Note that if solutions are included in the exercises file, they will also be imported. In our example:
* Exercise 1 (dark blue below): in Show Solution mode (indicated by the availability of the Hide Solution option, dark green below), the solution is visible (red below).
* Exercise 2 (light blue below): in Show Solution mode (again indicated by the availability of the Hide Solution option, light green below), no solution is available (orange below).

<img src="https://github.com/user-attachments/assets/9a01c0fa-1776-4154-9a40-c276dcdbceac" Width=440 />
   <img src="https://github.com/user-attachments/assets/ecd68b45-8f86-4b16-a27a-5cde56480d1c" Width=440 />

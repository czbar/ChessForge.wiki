To open a Workbook, select `File -> Open Workbook` from the main menu. The standard Open File dialog will be invoked. You can open 3 types of files.

# Chess Forge Workbook

Most of the time, you will want to open a regular Chess Forge Workbook.  A Chess Forge Workbook has extension `.pgn` and contains special headers that identify the file as a Workbook. See [Chess Forge File Format](Chess-Forge-File-Format) for technical details.

# Generic PGN File

If you selected a non-ChessForge, "generic" PGN file, the program would identify all games in the file and display them in a selectable list. 

<img src="https://user-images.githubusercontent.com/110824781/204092531-5e6c269a-7520-4a56-8c9f-222a18446601.png" Width=600 />

&nbsp;

The games that you select will be merged into a single Study variation tree. A Workbook will be created with one chapter containing the just created Study tree.

Note that you will be able to access the original file again (through other menus from the Chapters View) and import other games from it into your Workbook as Model Games or Exercises.
 

# Legacy CHF File

If you used an early pre-release version of Chess Forge (before 0.6.0) to create Workbooks, you can change the filter's extension to `.chf` ("Legacy CHF") and load your file. 

<img src="https://user-images.githubusercontent.com/7270924/195859258-ba3782b6-858c-40f3-a80a-a6577e4cf7d5.png" Width=300 />

&nbsp;

It will be converted to the current `.pgn` format.

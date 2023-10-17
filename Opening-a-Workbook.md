To open a Workbook, select `File -> Open Workbook` from the Main Menu:

<img src="https://github.com/czbar/ChessForge/assets/110824781/a0e9d1ad-e980-4aa2-9545-2d83889bb7d4" Width=250 />

&nbsp;

The standard `Open File` dialog will be invoked. You can open 2 types of files.

## Chess Forge Workbook

Most of the time, you will want to open a regular Chess Forge Workbook.  A Chess Forge Workbook has extension `.pgn` and contains special headers that identify the file as a Workbook. See [Chess Forge File Format](Chess-Forge-File-Format) for technical details.

## Generic PGN File

If you selected a non-ChessForge, "generic" PGN file, the program would identify all games in the file and display them in a selectable list. 

<img src="https://github.com/czbar/ChessForge/assets/110824781/8f472da9-9f85-478c-a7e3-3db461845b86" Width=600 />

&nbsp;

The games that you select will be merged into a single Study variation tree. A Workbook will be created with one chapter containing the just created Study tree.

Note that you will be able to access the original file again (through other menus from the Chapters View) and import other games from it into your Workbook as Model Games or Exercises.
 
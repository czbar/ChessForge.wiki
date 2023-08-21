A Chess Forge workbook can be easily created from a PGN file. Chess Forge will handle any standard PGN files like those downloaded from lichess.org / chess.com or exported from programs like ChessBase.

## Open PGN File
Open a PGN file the same way you would open a Chess Forge workbook i.e. by selecting `File -> Open Workbook` from the Main Menu. If the program detects that the file is not a Chess Forge workbook, it will present you with a dialog listing the content of the file.

In Chess Forge terminology, the program recognizes `Games` and `Exercises` where the former is a regular PGN entity, namely a game starting from the initial position, while the latter is a commonly used extension of the PGN standard, allowing game fragments starting from any position.

As an example, lichess.org studies often comprise `Exercises`, sometimes mixed with `Games`. Such studies can be downloaded from lichess.org and opened in Chess Forge as described here.
   
## Select Items to Import

Chess Forge opens a dialog listing all `Games` and `Exercises` found in the file. Select the items that you would like to import into the new workbook.

![image](https://user-images.githubusercontent.com/7270924/212293524-f018d41c-f83b-4c22-a9f5-7ebf8e241a3e.png)

<img src="https://github.com/czbar/ChessForge/assets/110824781/1920faca-7597-4fc0-9bae-992176c26c6c" Width=300 />


## Options for Creating the Workbook

Underneath the list of items, there are import options to select.

The first check box allows you to determine whether you want to create a workbook with a single `Chapter` or a separate chapter for each selected `Game`. 

Then, the radio buttons below, let you choose whether to just create a `Study Tree` by merging the games, or also include the individual games in the workbook's Games section, or only import the games without creating a Study Tree. 

### Single Chapter

If the `Create Chapter per Game` option is left unchecked, all items will be imported into one chapter:
* A Study Tree will be created by merging all selected Games or it will be created empty if you chose the `Copy Games into Games Section Only` option.
* All selected Games will be placed in the Games section of the Chapter unless you selected the `Merge Games into Study Tree only` option.
* All selected Exercises will be placed in the Exercises section of the Chapter.

### Multiple Chapters

If you select the `Create Chapter per Game` option, a Chapter will be created for each selected game:
* A Study Tree in each chapter will be created from the single game for which the chapter was created, or it will be left empty if you chose the `Copy Games into Games Section Only` option.
* The Chapter's Game will be added in the Games section of the Chapter unless you selected the 'Merge Games into Study Tree only" option.
* Each selected Exercise will be placed in the Chapter created for the last Game before the given Exercise in the items list.


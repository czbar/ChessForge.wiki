Chess Forge stores its workbooks in files with the .pgn extension, one workbook per file. It uses the standard PGN syntax with additional headers and keywords. Therefore, any PGN reader/viewer software should be able to open Chess Forge workbooks while ignoring the Chess Forge specific extensions that it will not be able to interpret. 

# Workbook PGN File Structure

A Chess Forge workbook file consists of multiple PGN "games". A game may represent:
* The workbook preface.
* A study tree.
* A model game.
* An exercise.

## Workbook Preface

This a dummy "game" with headers that identify the file as a Chess Forge workbook.
The game does not contain any moves but may contain a comment.

    [ChessForgeWorkbook "My Favorite Opening"]
    [TrainingSide "Black"]
    [Date "2022.10.03"]
    [White "Chess Forge"]
    [Black "Workbook File"]
    [Result "*"]
    
    {This is a Chess Forge training workbook for your favorite opening}
    
    *

All the above headers, except `Date` are mandatory. The `ChessForgeWorkbook` header must be the non-empty line in the file, for it to be recognized as a Chess Forge workbook.

The value in the `ChessForgeWorkbook` header will be considered the title of the workbook and displayed in Chess Forge's interface.

The value for `TrainingSide` could be `White`, `Black` or `None`.

The value for `Result` as well as the result in the game's body should be `*`. Other values do not make sense there but as long as they are PGN-legal they won't break anything.  

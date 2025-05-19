Chess Forge stores its workbooks in files with the .pgn extension, one workbook per file. It uses the standard PGN syntax with additional headers and keywords. Therefore, any PGN reader/viewer software should be able to open Chess Forge workbooks while ignoring the Chess Forge specific extensions that it will not be able to interpret. 

Where possible, Chess Forges uses the same PGN extensions as the lichess.org web site. For example, the keywords `%cal` and `%csl` are used to describe locations of arrows and circles drawn on the board.

# Workbook PGN File Structure

A Chess Forge workbook file consists of multiple PGN "games". A game may represent:
* The workbook preface.
* A study tree.
* A model game.
* An exercise.

## Workbook Preface

The Workbook Header is essentially a dummy "game" with headers that identify the file as a Chess Forge workbook. It does not contain any moves but may include a comment.

    [ChessForgeWorkbook "My Favourite Opening"]
    [Annotator ""]
    [WorkbookVersion "1.2"]
    [Guid "4305aca6-ddd6-40b6-93a4-0832ca11b02d"]
    [TrainingSide "White"]
    [StudyBoardOrientation "White"]
    [GameBoardOrientation "White"]
    [ExerciseBoardOrientation "None"]
    [White "CHESS FORGE"]
    [Black "WORKBOOK"]
    [Result "*"]
    {This PGN Workbook is optimized for viewing in Chess Forge https://sourceforge.net/projects/chessforge/.
    Chess Forge is a Free and Open Source Windows application.}
    
    *
    
The `ChessForgeWorkbook` tag is mandatory for the file to be recognized as a Chess Forge workbook. It will be treated as the title of the workbook and displayed in the Chess Forge interface.

`WorkbookVersion`, `Guid` are internally generated values when saving the workbook.

Other values should be populated as explained below. However, if they are left blank, the system will prompt the user with the Workbook Options dialog box to fill them in:

* `Annotator` represents the author of the Workbook 
* `TrainingSide` could be **White**, **Black** or **None**. Any other value will be interpreted by Chess Forge as White
* `StudyBoardOrientation` could be **White** or **Black**
* `GameBoardOrientation` could be **White** or **Black**
* `ExerciseBoardOrientation`could be **White**, **Black** or **None** where none means that Chess forge will orient the board so the side on the move is at the bottom
* `White` - not required by Chess Forge however required by other PGN viewers to read the file
* `Black` - not required by Chess Forge however needed by other PGN viewers to read the file
* `Result`- not required by Chess Forge however needed by other PGN viewers to read the file. PGN-legal values are **1-0**, **0-1**, **1/2-1/2**, *  

## Chapters

The rest of the file comprises one or more Chapters.  

Each chapter contains
* Exactly one study tree.
* Zero, one or multiple model games.
* Zero, one or multiple exercises.
* Zero, one or multiple bookmarks.
* Optional introduction

### Study Tree 

The Study Tree is essentially a dummy PGN "game" containing the chapter's training variation tree. It must be the first "game" in the chapter, with `ContentType` set to "Study Tree" and `ChapterTitle`, which will be displayed in the Chess Forge interface (see below).

`Guid` is internally generated value when saving the workbook.

`Annotator` represents the author of the Chapter.

`Index Depth` stores the level of the Variation Index used by the Study Tree the last time it was viewed (See [Self Indexing View](Self-Indexing-View) for more details). 

`White`, `Black` and `Result` are used for compatibility with other PGN viewers and `Preamble "Line"` tags are planned for future use.

    [ChapterTitle "Intro Chapter"]
    [Guid "af11501c-d428-4082-aa38-d971fb259f8a"]
    [Annotator ""]
    [ContentType "Study Tree"]
    [White "CHAPTER"]
    [Black "Intro Chapter"]
    [IndexDepth "4"]
    [Result "*"]
    [Preamble "Line 1"]
     ...
    [Preamble "Line N"]
    
    1. d4 Nf6 2. c4 g6 3. Nc3 (3. Bg5 Bg7 4. Nc3 d6 (4... d5 5. Bxf6 Bxf6 6. Nxd5 
    (6. cxd5 c5 7. dxc5 Nd7 (7... Na6)) 8. e3 *

The chapter Id's are maintained internally by the program and may change from session to session. They are saved by the program in the file purely to help with human readability. They are ignored by the program when reading the file.

The value of `ChapterTitle` will be displayed in the program's GUI.

The value of `Content` must be set to "Study Tree".

The values for `White` and `Black` are not interpreted. They serve to satisfy requirements of other PGN viewers.

The value for `Result` as well as the result in the game's body should be `*`. Other values do not make sense there but as long as they are PGN-legal they can be used.  

The header may contain multiple `Preamble` lines. They will be combined into a single text and shown in the GUI in the Study Tree's description.

### Model Games 

A chapter may or may not include Model Games. These are regular PGN games with some additional headers.

    [ChapterId "1"]
    [ChapterTitle "Intro Chapter"]
    [Event "Some Place"]
    [ContentType "Model Game"]
    [White "Player 1"]
    [Black "Player 2"]
    [Result "1-0"]
    [Preamble "Line 1"]
     ...
    [Preamble "Line N"]
    
    1. d4 Nf6 2. c4 g6 3. Nc3 (3. Bg5 Bg7 4. Nc3 d6 (4... d5 5. Bxf6 Bxf6 6. Nxd5 
    (6. cxd5 c5 7. dxc5 Nd7 (7... Na6)) 8. e3 1-0

The value of `Content` must be set to `Model Game`.

The `ChapterTitle` is only included for human readability and will be ignored by the program.  Only the value from the Study Tree is used by the program. 

As in the Study Tree, the header may contain multiple `Preamble` lines. They will be combined into a single text and shown in the GUI in the Games's description.

### Exercises 

A chapter may or may not include Exercises. An exercise uses the same format as a regular PGN game except that it may start from any position.

The starting position is defined by the `FEN` header.

    [ChapterId "1"]
    [ChapterTitle "Intro Chapter"]
    [Event "Intro Chapter"]
    [ContentType "Exercise"]
    [White "Player 1"]
    [Black "Player 2"]
    [FEN "rnbqkbnr/pppp1ppp/8/4p3/5PP1/8/PPPPP2P/RNBQKBNR b KQkq - 0 2"]
    [Result "0-1"]
    [Preamble "Line 1"]
     ...
    [Preamble "Line N"]
    
    1. ... Qh4# 0-1

The value of `Content` must be set to `Exercise`.

As in the Study Tree, the header may contain multiple `Preamble` lines. They will be combined into a single text and shown in the GUI in the Exercise's description.


# PGN Format Extensions

Chess Forge uses the standard PGN as much as possible to maintain compatibility with other PGN viewers/editors. Some PGN extensions needed in Chess Forge have already been implemented elsewhere in which case the program used them in the same manner as they were implemented in lichess.org. That feels appropriate as lichess.org is also an Open Source project.

## Headers

See the sections above for discussion of the extension headers. There are a number of new ones that serve Chess Forge's unique needs.

## Keywords

Chess Forge uses some special keywords/commands that follow the general guidance of enclosing them with square brackets and prefixing with the `%` character. 
* `%cal` as used by lichess.org, indicates an arrow on the board e.g. `[%cal Gd8d1,Re1d1]`.
* `%csl` as used by lichess.org, indicates a circle over a square on the board e.g. `[%csl Rf2]`.
* `%eval` as used by lichess.org, indicates engine evaluation e.g. `[%eval 0.23]`.
* `%bkm` Chess Forge specific, indicates a bookmarked position. 

Chess Forge stores its workbooks in files with the .pgn extension, one workbook per file. It uses the standard PGN syntax with additional headers and keywords. Therefore, any PGN reader/viewer software should be able to open Chess Forge workbooks while ignoring the Chess Forge specific extensions that it will not be able to interpret. 

Where possible, Chess Forges uses the same PGN extensions as the lichess.org web site. For example, `Event` is interpreted as the chapter's title similar to chapters in lichess's studies, keywords `%cal` and `%csl` are used to describe locations of arrows and circles drawn on the board.

# Workbook PGN File Structure

A Chess Forge workbook file consists of multiple PGN "games". A game may represent:
* The workbook preface.
* A study tree.
* A model game.
* An exercise.

## Workbook Preface

This is a dummy "game" with headers that identify the file as a Chess Forge workbook.
The game does not contain any moves but may contain a comment.

    [ChessForgeWorkbook "My Favorite Opening"]
    [TrainingSide "Black"]
    [Date "2022.10.03"]
    [White "Chess Forge"]
    [Black "Workbook File"]
    [Result "*"]
    
    {This is a Chess Forge training workbook for your favorite opening}
    
    *

All the above headers, except `Date` are mandatory. The `ChessForgeWorkbook` header must be the first non-empty line in the file, for it to be recognized as a Chess Forge workbook.

The value in the `ChessForgeWorkbook` header will be considered the title of the workbook and displayed in Chess Forge's interface.

The value for `TrainingSide` could be `White`, `Black` or `None`.

The value for `Result` as well as the result in the game's body should be `*`. Other values do not make sense there but as long as they are PGN-legal they won't break anything.  

The values for `White` and `Black` are not interpreted. They serve to satisfy requirements of other PGN viewers.

## Chapters

The rest of the file comprises 1 or more Chapters.  

Each chapter contains
* Zero or one study tree.
* Zero, one or multiple model games.
* Zero, one or multiple exercises.

There is no separate "game" to start a chapter like there is for the workbook. The chapter's title will be included in the headers for each of the chapter's components.

### Study Tree 

The Study Tree is a PGN "game" with the chapter's training variation tree.

    [Event "Intro Chapter"]
    [Chapter "1"]
    [ContentType "Study Tree"]
    [White "Chess Forge"]
    [Black "Study Tree"]
    [Result "*"]
    
    1. d4 Nf6 2. c4 g6 3. Nc3 (3. Bg5 Bg7 4. Nc3 d6 (4... d5 5. Bxf6 Bxf6 6. Nxd5 
    (6. cxd5 c5 7. dxc5 Nd7 (7... Na6)) 8. e3 *

The value of the `Event` header will be interpreted as the Chapter's title. Since this is a standard PGN header, it should be shown in other PGN viewers too which is why no special Chess Forge specific header was introduced for this purpose.

The value of the `Chapter` header is the number of the chapter with the first chapter assigned number `1`. The number is not permanent, and it may change as chapters are inserted or removed. The chapters' numbers are maintained internally by the program.

The value of `Content` must be set to "Study Tree".

The values for `White` and `Black` are not interpreted. They serve to satisfy requirements of other PGN viewers.

The value for `Result` as well as the result in the game's body should be `*`. Other values do not make sense there but as long as they are PGN-legal they can be used.  

### Model Games 

A chapter may or may not include Model Games. These are regular PGN games with some additional headers.

    [Event "Intro Chapter"]
    [Chapter "1"]
    [ContentType "Model Game"]
    [White "Player 1"]
    [Black "Player 2"]
    [Result "1-0"]
    
    1. d4 Nf6 2. c4 g6 3. Nc3 (3. Bg5 Bg7 4. Nc3 d6 (4... d5 5. Bxf6 Bxf6 6. Nxd5 
    (6. cxd5 c5 7. dxc5 Nd7 (7... Na6)) 8. e3 1-0

The meaning of the `Event` and `Chapter` headers is the same as in the Study Tree. Their values serve to bring together components of the same chapter.

The value of `Content` must be set to `Model Game`.

### Exercises 

A chapter may or may not include Exercises. An exercise uses the same format as a regular PGN game except that it may start from any position.

The starting position is defined by the `FEN` header.

    [Event "Intro Chapter"]
    [Chapter "1"]
    [ContentType "Exercise"]
    [White "Player 1"]
    [Black "Player 2"]
    [FEN "rnbqkbnr/pppp1ppp/8/4p3/5PP1/8/PPPPP2P/RNBQKBNR b KQkq - 0 2"]
    [Result "0-1"]
    
    1. ... Qh4# 0-1

The meaning of the `Event` and `Chapter` headers is the same as in the Study Tree and Model Game. 

The value of `Content` must be set to `Exercise`.

# PGN Format Extensions

Chess Forge uses the standard PGN as much as possible to maintain compatibility with other PGN viewers/editors. Some PGN extensions needed in Chess Forge have already been implemented elsewhere in which case the program used them in the same manner as they were implemented in lichess.org. That feels appropriate as lichess.org is also an Open Source project.

## Headers

See the sections above for the extension headers. There are a number of new ones that serve Chess Forge's unique needs.

In the case of the `Event` header it is the interpretation of the value that has changed from the original intent. As already noted above, it is interpreted as the chapter's title. 
  
## Keywords

Chess Forge uses some special keywords/commands that follow the general guidance of enclosing them with square brackets and prefixing with the `%` character. 
* `%cal` as used by lichess.org, indicates an arrow on the board e.g. `[%cal Gd8d1,Re1d1]`.
* `%csl` as used by lichess.org, indicates a circle over a square on the board e.g. `[%csl Rf2]`.
* `%eval` as used by lichess.org, indicates engine evaluation e.g. `[%eval 0.23]`.
* `%bkm` Chess Forge specific, indicates a bookmarked position. 

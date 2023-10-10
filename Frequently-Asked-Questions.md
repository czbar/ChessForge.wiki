# Installation and Use
## Is Chess Forge free?
Yes, Chess Forge is Free and Open Source Software. It can be freely used and shared. 

## What platforms does Chess Forge run on?
Chess Forge is a Microsoft Windows application. The [default distribution](https://sourceforge.net/projects/chessforge/) is built as a 64-bit application. 

## What is the easiest way to install Chess Forge?

**(NOTE: this paragraph applies to version 0.9.1 and higher, to be published by 25th of February 2023)** The easiest way is to navigate to [this web page](https://sourceforge.net/projects/chessforge/) and click the prominent green button to download `ChessForge.msi`. Double click on the downloaded file to install the program.

Alternatively, you can install Chess Forge as a portable application by downloading one of the distribution archives and unzipping it into a folder of your choice. With this method you can even run Chess Forge from a USB memory stick.

For detailed information see [the installation info page.](Installation)

# Functionality
## What is the main purpose of Chess Forge?
The goal of developing Chess Forge was to allow chess players to combine the ability to build or collect opening repertoires, study tactics, endgames and be able to test the acquired knowledge using a single program.

## How does Chess Forge test my knowledge?

There are 3 ways in which you can test your knowledge. 

Firstly, you can switch to the Training mode from any position in the Study Tree or a Game. In this mode, you can make moves and have them checked against the source Study or Game. Chess Forge will tell you if your move was in the source and what the alternatives were, if any. If your move was not in the source, it will automatically start a game against the engine from the current position. You can then roll back your training to any earlier position and start over. 

The other 2 ways use Exercises. In any exercise, be it a combination, endgame or any other kind of position, you can choose to test yourself in either the Guess Next Move or the Submit Analysis mode.

## I want to test myself in the Guess Next Move or the Submit Analysis mode in a position from a Study Tree or a Game. How do I do that?

Create an exercise for the position you want to test yourself in. Simply right click on the position and choose `Select Exercise from Here`. The Exercise will be instantly created, and you can run the test there. 

## Ok, the program looks great but how do I get interesting content for it?

Chess Forge imports PGN files and converts them to the workbook format (in essence, it just adds some Chess Forge specific headers). Therefore, you can use any PGN source like lichess.org's studies or exports from Chessbase to load them into the program and work with.

Of course, you can create the content yourself or extend the existing one. Chess Forge has rich editing capabilities, can merge multiple sources together, whole or per line, etc.

Last but not least, there is a curated collection of Chess Forge workbooks at [the Chess Forge web site](https://chessforge.sourceforge.io/). 

## Is Chess Forge a database of chess games?

No, Chess Forge is not a database. You can have workbooks with large numbers of games but the program is not designed for storage and search through large games collections.

When online, the program does connect to lichess.org's database and use the site's API to retrieve opening statistics for the current position in Chess Forge, as well as Top Games played from that position. You can import any of those games into Chess Forge with a couple of mouse clicks. 

## Can I play or analyze with a chess engine?

Absolutely, the Stockfish engine is included in the distribution. You can turn it on and off at any point, even during training or when solving exercise. This could be construed as cheating by your coach, though ;)   

## Can I use Chess Forge to view and edit PGN files?

Yes, but be aware that the files will be adapted to Chess Forge's format which is an extension of PGN. If the PGN file you are opening is not already in the Chess Forge format, the program will offer to create a Workbook from the file's content.  Compared with the original file, the Workbook will have some extra entries (e.g., a new "game" that serves to identify the file as Chess Forge's workbook) and some additional headers in individual games (e.g., unique identifiers that support cross-linking of various content) while some header items may be dropped.

Conversely, PGN files (i.e., Workbooks) created by Chess Forge can be viewed in various PGN viewers or uploaded to chess web sites accepting PGN. Naturally, some Chess Forge specific content will be ignored by those tools.                
Ro create Private Library follow the steps below:

## 1. Find or create an Http/Https location

To create a **Private Chess Forge Library**, you need access to a Web server where you can deploy files that can be accessed using the `http/https` protocol. If you already have a web site hosted somewhere, you can create a library there.

However, if you are not hosting any web sites yet, there are some options to do it for free.  We recommend that you [create a GitHub account for yourself](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github) and build a [GitHub Pages](https://docs.github.com/en/pages/quickstart) web site. Creating a site on Github Pages does require a certain degree of technical skills. 

_Unfortunately, shared locations on OneDrive or Google Drive will not work, as they do not offer access to the stored files by concatenating the shared location with the file name._

## 2. Create the content listing

The repository location needs to contain a plain text file named `LibraryContent.txt`. The file lists the content of the library, which is built of 3 tiers:
  1. `Bookcases` - each Bookcase contains one or more shelves.
  2. `Shelves` - each Shelf contains one or more Books.
  3. `Books` - each Book entry contains a relative link to the Chess Forge PGN workbook.

A sample content of the `LibraryContent.txt` file is shown below:

    Bookcase:Tournaments
    Description: Games from tournaments and matches.

        Shelf:World Championship 
        Description: Games from World Championship Matches.
       
          Book:Men's World Championships
          Description: All games from Men's World Championship Matches and Tournaments.
          File:Tournaments/Mens World Individual Championships.pgn

          Book:World Rapid Championship 2023 (Men)
          Description: World Rapid Championship (Men), Samarkand, December 2023.
          File:Tournaments/World Rapid Chess Championship Men 2023.pgn

          Book:World Rapid Championship 2023 (Women)
          Description: World Rapid Championship (Women), Samarkand, December 2023.
          File:Tournaments/World Rapid Chess Championship Women 2023.pgn

    Bookcase:Strategy Morsels
    Description:Small studies of specific strategic questions.

        Shelf:
        Description: 
    
          Book:Black King into the Line of Fire
          Description: Black king hides in open view (semi-open b-file) on the queenside.
          File: Strategy/Strategy Ke8-d8-c7.pgn

Note that:
* LibraryContent.txt file is in the plain text format.
* There can be multiple `Bookcases` specified in the file.
* The `Bookcase/Shelf/Books` ordering must be observed where a `Shelf` can have multiple `Books` and a `Bookcase` can have multiple `Shelves`.  
* The `Description` entries are optional and can be empty or omitted altogether. 
* The `File` entry points to the relative location of the PGN workbook at the library's address. Chess Forge will concatenate the library's Http/Https address with the value in the `File` entry to locate the workbook.
* All the indents are optional, and they are only used to improve human readability of the content. Chess Forge ignores them.

## 3. Upload Workbooks

Place your PGN workbooks in the repository of your private library, making sure that the `File` values specified in each workbook's entry in the LibraryContent.txt file match the actual location of the workbook. 

## 4. Setting up a repository as Chess Forge Private Library:

Make Chess Forge aware of your library by adding the library's address via the [Online Libraries dialog](Managing-Online-Libraries). 


![image](https://github.com/czbar/ChessForge/assets/110824781/eb9c8579-7f79-41b7-8b96-0d3e6df5a837)


You can now access your library directly from the main menu `File -> Online Library - Private` or via the above-mentioned dialog.

If you configure more than one private library, the main menu will open the one that was accessed last. 


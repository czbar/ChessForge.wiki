Online libraries allow the user to access PGN workbooks directly on the Internet. Chess Forge comes with one such library, referred to as **Public**, that can be accessed from the main menu `File -> Online Library - Public`.

In addition, users can create their own libraries, referred to as **Private**, that can then be accessed from the main menu as well `File -> Online Library - Private`.

To create a Private Chess Forge Library, you need a public location on the Internet that can be accessed with the `http/https` protocol. For example, you can configure a location on your OneDrive or Google Drive for that purpose.

For such a location to work as a private Chess Forge library, it needs to contain a plain text file named LibraryContent.txt.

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


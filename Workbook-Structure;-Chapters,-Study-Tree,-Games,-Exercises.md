Workbook is the topmost entity in the Chess Forge's data hierarchy. It is stored as a single file (see [Chess Forge File Format](Chess-Forge-File-Format)).

Chess Forge operates on one Workbook at a time. Each Workbook contains one or more Chapters. A Chapter will have one Study Tree and any number of Model Games and Exercises.

# Chapters

<img src="https://user-images.githubusercontent.com/7270924/198872838-79d69876-4c19-46af-b912-ee62df451803.png" Width=350 />


# Study Tree

Study Tree, referred to simply as Study, is a mandatory component of a Chapter. Even if a Chapter makes no use of it (because, say, it only includes Exercises), the Study will exist there, albeit empty. Study Tree is used to record specific variations and sub-variations including notes and evaluation of moves and positions if needed.

<img src="https://user-images.githubusercontent.com/7270924/198872960-a27d251b-c62a-4adf-9915-7f21d046c789.png" Width=700 />

# Model Games

Model Games, referred to simply as Games, are an optional part of a Chapter. There could be no Games in a Chapter or there could be many.

To see multiple games in a specific chapter go to `Chapters` view (green below) and click on `Games` (red below). Alternatively you can bring up the right click menu and select `Expand All` (blue below):

<img src="https://github.com/czbar/ChessForge/assets/110824781/d9c94f83-2d3e-4d70-bf6a-cea7f84b9195" Width=700 />

&nbsp;

The list of all games in the chapter (or all chapters) appears (green below). You can hover a mouse over a specific game to see its final position (red below):

<img src="https://github.com/czbar/ChessForge/assets/110824781/919d6075-70ec-400d-9ec3-f6ae5af0331d" Width=650 />

&nbsp;

Double click on the game you want to work with to open `Game` view (red below). Use Game navigation arrows to move between games of the current chapter (greenbelow) or Chapter navigation arrows to move to the games in another chapter (blue below):

<img src="![image](https://github.com/czbar/ChessForge/assets/110824781/1e44e78d-45a3-43c8-ac82-0c1baf4632a6)" Width=650 />

&nbsp;

# Exercises

Exercises are also optional. Technically, the difference between Exercises and Games is that the former can start from any position.

<img src="https://user-images.githubusercontent.com/110824781/202825054-4dfb4861-0d42-42f0-995d-9423e7f56951.png" Width=650 />

&nbsp;

In Chess Forge, Exercises are presented differently to Games. Unlike Games, they are shown with the starting diagram and the text of the game is hidden until the `Show/Edit Solution` link is clicked.


     
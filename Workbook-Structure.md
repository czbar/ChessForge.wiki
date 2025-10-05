Workbook is the topmost entity in the Chess Forge's data hierarchy. It is stored as a single file (see [Chess Forge File Format](Chess-Forge-File-Format)) and is effectively the document you are working on.

Chess Forge operates on one Workbook at a time.

## Chapters

Each Workbook contains one or more Chapters. A `Chapter` will have one `Study` Tree and any number of Model `Games`, `Exercises` and `Bookmarks` and optionally `Intro` section:

<img src="https://github.com/czbar/ChessForge/assets/110824781/88376659-5e69-4646-80d9-03f821a0008b" Width=350 />

For more details on working with Chapters see [Chapter section in User's Manual](User's-Manual#chapter)

### Intro

Chapter Intro enables you to create descriptive introduction into the chapter.

<img src="https://github.com/czbar/ChessForge/assets/110824781/373a23c0-97d9-4d4a-ae3d-ab23b3ff6b99" Width=500 />

&nbsp;

For more details on working with Intro see [Intro section in User's Manual](User's-Manual#intro)

### Study Tree

Study Tree, referred to simply as Study, is a mandatory component of a Chapter. Even if a Chapter makes no use of it (because, say, it only includes Exercises), the Study will exist there, albeit empty. Study Tree is used to record specific variations and sub-variations including notes and evaluation of moves and positions if needed.

<img src="https://github.com/czbar/ChessForge/assets/110824781/64954863-2b60-4fb2-b69e-a23ee05f6f8c" Width=900 />

&nbsp;

For more details on working with study tree see [Study Tree section in User's Manual](User's-Manual#study-tree).

### Model Games

Model Games, referred to simply as Games, are an optional part of a Chapter. There could be no Games in a Chapter or there could be many.

<img src="https://github.com/czbar/ChessForge/assets/110824781/f64d8cc5-9b88-49dc-bb97-b9fbdc51521f" Width=800 />

&nbsp;

For more details on working with games see [Games section in User's Manual](User's-Manual#games).

### Exercises

Exercises are also optional. Technically, the difference between Exercises and Games is that the former can start from any position.

<img src="https://github.com/czbar/ChessForge/assets/110824781/6915e004-de13-4b7a-ad1c-6695a683d0b7" Width=800 />

&nbsp;

For more details on working with exercises see [Exercises section in User's Manual](User's-manual#exercises).

In Chess Forge, Exercises are presented differently to Games. Unlike Games, they are shown with the starting diagram and the text of the game is hidden until the `Show/Edit Solution` link is clicked.

### Bookmarks

A bookmark is a shortcut for quick access to a specific position in the Study, Game or Exercise. You can access that bookmark at any time to view that position again without having to search for it:

<img src="https://github.com/czbar/ChessForge/assets/110824781/75be06ff-202d-45ff-abdb-a3c0b1edce96" Width=800 />

&nbsp;

For more details on working with bookmarks see [Bookmarks section in User's Manual](User's-manual#bookmarks).
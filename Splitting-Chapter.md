Use Split Chapter function to divide the current chapter into new chapters using specific criteria such as ECO, Date, or Round Number (red below)

<img src="https://github.com/user-attachments/assets/ff04aa11-7e4b-494a-bfda-416b3f4e8ef7" Width=300 />

&nbsp;

Populate the required options under Split by (green below) and Granularity (blue below). Note that 2 parameters are related and `Granularity` options change according to what option is selected under `Split by`

### ECO

Splits the chapter using the Encyclopedia of Chess Openings code (`ECO`). The `Granularity` section allows you to choose how exactly to divide the chapter:

<img src="https://github.com/czbar/ChessForge/assets/110824781/b78edb6b-8ce7-4611-8c6a-617dc7c87301" Width=350 />

**A..E** - generates up to 5 chapters, consolidating all games marked as Axx (whether A00 or A99) into a single chapter.  Similarly, games with codes from B00 to B99 will be placed in another single chapter, following the same pattern for Cxx, Dxx, and Exx.

**A0..E9** - generates up to 50 chapters, consolidating all games marked as A0x (whether A01 and A09) into a single chapter. Similarly, games with codes from A10 to A19 will be placed in another single chapter, following the same pattern for A2x, A3x, ..., E8x, E9x.

**A00..E99** - generates up to 500 chapters, consolidating all games marked as A00 into a single chapter. Similarly, games with codes A01 will be placed in another single chapter, following the same pattern for A02, A03, ..., E98, E99.

If there are any Exercises, since they do not have ECO's, they will be placed in a separate chapter.

### Split by Date

In the `Granularity` section, you can choose whether newly created chapters will contain games from the same year, month or day:

<img src="https://github.com/czbar/ChessForge/assets/110824781/85e8e918-b915-456f-8246-8c6861ea3cee)" Width=350 />

&nbsp;

### Split by Round Number

Divides the chapter into chapters containing games and exercises from the same round.

<img src="https://github.com/czbar/ChessForge/assets/110824781/7a2b1dc2-a899-4371-b4c8-f1e21bb57a9a)" Width=350 />
 
&nbsp;

## Move games to existing chapters according to their ECO

If you check the `Move games to other chapters per ECO` box, the `Split` related part of the dialog will turn blank as it is no longer relevant.

<img src="https://github.com/czbar/ChessForge/assets/110824781/7bbf689d-fbd3-4a51-a4f2-84556fd61124" Width=350 />

Pressing `OK` now will prompt the program to search for the most suitable chapters to host the games from the current chapter, based on their ECO codes.

This function is useful when organizing games downloaded from chess.com or lichess.org for a particular player. If you've downloaded recent games from a player's account, saved them to a new workbook, and split the chapter by ECO, you can use this function. After playing additional games, when you download them to a new chapter in the same workbook, you might not want to split this new chapter into specific opening chapters as this could create extra chapters for games with openings already placed elsewhere. Instead, the program helps you find the best existing chapter for each new game, leaving any unmatched games in the original download chapter."

The `Split Chapter` function enables users to split the current chapter into multiple new chapters based on specific criteria (`ECO`, `Date`, `Round Number`) or to find appropriate chapters to move the games to based on their ECO codes.

## Split the current chapter into multiple new chapters

Populate the `Split By` (red below) and `Granularity` (green below) options as required:

<img src="https://github.com/czbar/ChessForge/assets/110824781/3209111d-65eb-4158-80c5-8a81b060cf95" Width=300 />

### Split by ECO

Splits the chapter using the Encyclopedia of Chess Openings code (`ECO`). The `Granularity` section allows you to choose how exactly to divide the chapter:

**A..E** - generates up to 5 chapters, consolidating all games marked as Axx (whether A00 or A99) into a single chapter.  Similarly, games with codes from B00 to B99 will be placed in another single chapter, following the same pattern for Cxx, Dxx, and Exx.

**A0..E9** - generates up to 50 chapters, consolidating all games marked as A0x (whether A01 and A09) into a single chapter. Similarly, games with codes from A10 to A19 will be placed in another single chapter, following the same pattern for A2x, A3x, ..., E8x, E9x.

**A00..E99** - generates up to 500 chapters, consolidating all games marked as A00 into a single chapter. Similarly, games with codes A01 will be placed in another single chapter, following the same pattern for A02, A03, ..., E98, E99.

If there are any Exercises, since they do not have ECO's, they will be placed in a separate chapter.

&nbsp;

## Split by Date

In the `Granularity` section, you can choose whether newly created chapters will contain games from the same year, month or day:

<img src="https://github.com/czbar/ChessForge/assets/110824781/a48c12a5-e37a-49c1-8ddd-b2b60de392cb" Width=300 />

&nbsp;

## Split by Round Number

Divides the chapter into chapters containing games and exercises from the same round.

<img src="https://github.com/czbar/ChessForge/assets/110824781/a26c23fd-9178-4cf7-a772-90f30bf99306" Width=300 />
 
# Move games to existing chapters according to their ECO

If you check the `Move games to other chapters per ECO` box, the `Split` related part of the dialog will turn blank as it is no longer relevant.

![image](https://github.com/czbar/ChessForge/assets/7270924/33660207-391a-4e44-951f-26d95dfbca41)

Pressing `OK` now will prompt the program to search for the most suitable chapters to host the games from the current chapter, based on their ECO codes.

One scenario where this function is extremely useful is when working on openings from games downloaded for a particular player. For instance, if you have downloaded all recent games from your (or another player's) account on lichess.org, saved them to a new workbook, and then split the chapter (there will be just one at that point of the scenario) by ECO.

Then, after you played some more games, you download those new games to a new chapter in the same workbook. At this point you probably don't want to split this new chapter into specific openings' chapters. That would likely create extra chapters for games with openings that were already placed in another chapter.

Instead, you can request the program to find the best existing chapter for each of the newly downloaded games. Chess Forge will do its best to locate the right chapter, but if it cannot find it for some of the games, those will be left in the original download chapter.

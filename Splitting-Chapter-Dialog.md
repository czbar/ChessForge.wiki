One purpose of this dialog is to allow the user to split the current chapter into multiple new chapters based on certain criteria. One can choose the Encyclopedia of Chess Openings code (`ECO`), the `Date`, or the `Round Number` as the criterion.

The other purpose is to find appropriate chapters to move the games to, based on their ECO codes.

# Split the current chapter into multiple new chapters

The sub-sections below describe the available criteria.

## Split by ECO

Splits the chapter using the Encyclopedia of Chess Openings code (`ECO`). The `Granularity` section allows you to choose how exactly to divide the chapter. If you choose the `A..E` option, you will end up with no more than 5 chapters as all games marked as Axx (be it A00 or A99) will be placed in a single chapter.  Similarly, games with codes from B00 to B99 will go into another single chapter and the same for Cxx, Dxx and Exx.

If you choose the `A0..E9` or the `A00..E99` option you may produce up to 50 chapters for the former or up to 500 chapters for the latter. For example, if the former is chosen, codes like A00 and A01 will be placed in the same chapter but A00 and A10 in separate ones. If the latter, each code will be placed in its own chapter.

If there are any Exercises, since they do not have ECO's, they will be placed in a separate chapter.

<img src="https://github.com/czbar/ChessForge/assets/110824781/3209111d-65eb-4158-80c5-8a81b060cf95" Width=300 />

&nbsp;

## Split by Date

In `Granularity` section you can choose whether newly created chapters will contain games from the same year, month or day:

<img src="https://github.com/czbar/ChessForge/assets/110824781/a48c12a5-e37a-49c1-8ddd-b2b60de392cb" Width=300 />

&nbsp;

## Split by Round Number

Divides the chapter into chapters with games and exercises from the same round.

<img src="https://github.com/czbar/ChessForge/assets/110824781/a26c23fd-9178-4cf7-a772-90f30bf99306" Width=300 />
 
# Move games to existing chapters according to their ECO

If you check the `Move games to other chapters per ECO` box, the `Split` related part of the dialog will turn blank as it is no longer relevant.

![image](https://github.com/czbar/ChessForge/assets/7270924/33660207-391a-4e44-951f-26d95dfbca41)

Pressing `OK` now will result in the program searching for the chapters most suitable to host the games from the current chapter, based on their ECO codes.

One scenario where this function is extremely useful, is when working on openings from games downloaded for a particular player. Say, you have downloaded all recent games from your (or another player's) account on lichess.org, saved them to a new workbook and then split the chapter (there will be just one at that point of the scenario) by ECO.

Then, after you played some more games, you download those new games to a new chapter in the same workbook. At this point you probably don't want to split this new chapter into specific openings' chapters. That would likely create extra chapters for games with openings that were already placed in another chapter.

Instead, you can request the program to find the best existing chapter for each of the newly downloaded games. Chess Forge will do its best to find the right chapter but if it cannot find it for some of the games, those will be left in the original download chapter.



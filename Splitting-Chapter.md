Use Split Chapter function to divide the current chapter into new chapters using specific criteria (red below):

<img src="https://github.com/user-attachments/assets/ff04aa11-7e4b-494a-bfda-416b3f4e8ef7" Width=300 />

&nbsp;

Populate the required options under `Split by` and `Granularity`. Note that 2 parameters are related and `Granularity` options change according to what is selected under `Split by`

### ECO

Splits the chapter using the Encyclopedia of Chess Openings code (dark green below). The `Granularity` section (light green below) allows you to choose how detailed the split is:

<img src="https://github.com/user-attachments/assets/e83ea8ea-bcb7-4964-a530-02b397f401b8" Width=600 />

&nbsp;

**A..E** - generates up to 5 chapters, consolidating all games marked as Axx (whether A00 or A99) into a single chapter.  Similarly, games with codes from B00 to B99 will be placed in another single chapter, following the same pattern for Cxx, Dxx, and Exx.

**A0..E9** - generates up to 50 chapters, consolidating all games marked as A0x (whether A01 and A09) into a single chapter. Similarly, games with codes from A10 to A19 will be placed in another single chapter, following the same pattern for A2x, A3x, ..., E8x, E9x.

**A00..E99** - generates up to 500 chapters, consolidating all games marked as A00 into a single chapter. Similarly, games with codes A01 will be placed in another single chapter, following the same pattern for A02, A03, ..., E98, E99.

If there are any Exercises, since they do not have ECO's, they will be placed in a separate chapter.

In our example, we will split chapter containing 26 games of Morphy (green below) by ECO with Granularity A0..E9 (red below):

<img src="https://github.com/user-attachments/assets/280b34d1-d881-4192-a8e2-6b5914273596" Width=600 />

&nbsp;

Press OK. System created 9 new chapters (dark green below) where all the games were placed accordingly. For exmaple, in chapter B4, five games were placed with ECOs B40 and B44 (light green below):

<img src="https://github.com/user-attachments/assets/22c9fd86-e2b1-4e60-88ca-fd3793a05b1a" Width=600 />

&nbsp;


### Date

Splits the chapter using the date the game was played on (dark blue below). In the `Granularity` section (light blue below), you can choose whether newly created chapters will contain games from the same year, month or day:

<img src="https://github.com/user-attachments/assets/091bb406-5813-4bfa-a636-941a8831c8cb" Width=350 />

&nbsp;

### Round

Divides the chapter into chapters containing games and exercises from the same round.

<img src="https://github.com/user-attachments/assets/08e47736-ebd6-4746-a69d-04c87e4d864c" Width=350 />
 
&nbsp;
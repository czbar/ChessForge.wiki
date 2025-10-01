Forsyth–Edwards Notation (FEN) is a standardized single-line text format that encodes a complete chess position, including piece placement, side to move, castling rights, en passant status, and move counters. Chess Forge fully supports FEN, allowing you to:
* Copy the FEN of any position for use outside the program.
* Paste a FEN string in relevant functions to quickly set up the desired position

## Copying FEN

To copy the FEN of a position, open the relevant view (Study, Game or Exercise) and select the move (blue below) to display the desired position on the main chess board. Then, using the right-click context menu of the main board (red below), select the `Copy the FEN to Clipboard` function (green below):

<img src="https://github.com/user-attachments/assets/305e9234-b3fa-4be8-84e1-2bb0c257bd5a" Width=1000 />

&nbsp;

System copied the FEN of our position into the clipboard:

> rq2k2r/1p2bppp/p1nppn2/8/4PB2/2N2Q1P/PP2BPP1/R2R2K1 w kq - 4 13


## Pasting FEN

In certain Chess Forge functions, setting up a position is required, and having a FEN string ready allows you to do this more quickly:

### Position Setup Dialog

When you run the `Create New Exercise` function, the system opens `Position Setup` dialog. Instead of manually setting up the position by dragging the desired pieces (blue below) onto the chess board, you can paste a FEN string into the FEN box (red below):

<img src="https://github.com/user-attachments/assets/61ba0c04-d011-42d3-be14-5290c557fae1" Width=600 />

&nbsp;

In our example, we copied to the clipboard the position of a Siberian Trap in the Smith-Morra Gambit. We run the `Create New Exercise` function and paste the FEN into the Position Setup dialog (red below). The system displays the position on the board (green below). When finished, we press `OK` (blue below): 

<img src="https://github.com/user-attachments/assets/11340bdd-930b-466a-8386-b18ba1308e7a" Width=600 />

&nbsp;

Once the Exercise Header is completed, the new exercise is created with the pasted position (red below):

<img src="https://github.com/user-attachments/assets/12bdb9e6-a8d3-4634-9871-2fb6d0c5a6c8" Width=900 />

&nbsp;


### Setup Position to Search For Dialog

When you run the `Find Positions` function, the system opens `Setup Position to Search for` dialog. Instead of manually setting up the position by dragging the desired pieces (blue below) onto the chess board, you can paste a FEN string into the FEN box (red below). After pressing the `OK` button, the system uses the position for the search (blue below). , similarly to how it is applied in the `Position Setup` dialog above.

<img src="https://github.com/user-attachments/assets/825a531f-02f6-4f41-be42-624aadb8c4fe" Width=400 />

&nbsp;




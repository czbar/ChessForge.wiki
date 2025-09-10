# Basic Editing

Perform the same editing tests as in the Games view: see
[Editing Game Tests](Editing-Game-Tests)

# Create an Exercise

* Select `Exercise -> Create New Exercise` from the context menu.
* Enter some data in the header.
* Set up a valid position. Click OK.
* Verify that moves can be entered. 

Repeat the above but set up an **invalid** position.
* Verify that the appropriate error is reported.

# Header

Same tests as in `Editing Game` apply. In addition, position setup must be tested.

* Double click in the header area of the Games Tab.
* Verify that editing the positions making it invalid produces an error.
* Change the position such that the first couple of moves in the solution are still valid but then there will be a move no longer valid in the change position. Verify that the program appropriately notifies the user.


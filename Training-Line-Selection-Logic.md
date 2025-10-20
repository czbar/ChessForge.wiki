## Training Line Ordering

Each branch of the training variation tree, beginning at the training start node and ending in a leaf node is a Training Line.

Let's say that we chose to begin our training at the starting position. Consider the following variation tree: `1.e4 c5 (1...e6 2.d4 d5) 2.Nf3 d6 (2...Nc6 3.Bb5) 3.d4`

The **first** Training Line is the line where the first child of each node is selected. In our example this is: `1.e4 c5 2.Nf3 d6 3.d4` 

The second child of the last fork (at 2.Nf3) defines the **next** line, which is: `1.e4 c5 2.Nf3 Nc6 3.Bb5` 

There is no third child at the last fork, so the **next** line is the one with the second child at the previous fork i.e.:  `1.e4 e6 2.d4 d5`

This is also the **last** Training Line as there are no more children at the 1.e4 fork and no other forks in the tree.

## Training Line Selection Logic

During a Training Session the user will have up to 3 options to request an automatic switch to another training line. Typically, this will take place when the user finished the current line and wants to test the next one. However, the option(s) to change the training will be available at other points as well.

Options to change the training line from the context menu or main menu (under `Training`).

1. `Go to the beginning` - restarts the training at the entry point. The next training line (i.e. the line that follows the current one) will be selected. If the current line is the last one, then the first line will be selected again.
2. `Next Training Line` - if available, the next training line will be selected. Otherwise, this option will be grayed out.
3. `Previous Training Line` - if available, the previous training line will be selected. Otherwise, this option will be grayed out.

## Training Line Availability

When is the next/previous training line available (as indicated by the non-grayed state of the corresponding menu item)? The program looks for the next/previous line from the current position in training. It traverses the variation tree upwards to find Workbook fork moves (i.e. Workbook moves with siblings a.k.a. alternatives). 

Note the `upwards` part. So, for example, if we are at the root node/move of the training variation tree there will be no next/previous training lines available. They will only show up once the training went past at least one Workbook fork.

In addition, the next/previous training lines will not be available if we are currently on the last/first training line respectively.

Note that selecting `Go to Beginning` menu option will select the next training line (again identified by traversing the training variation tree upwards). If we are on the last training line, the first one will be selected. 

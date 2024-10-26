## Version 1.10.1
November 2024 (to be released soon)

### New Features
* **Insert illustrative diagrams anywhere**

At any move in Study, Games or Exercise tabs you can insert a static diagram. 

![image](https://github.com/user-attachments/assets/6d7b5e06-7050-4a35-9f9c-b6a603c8c26b)

It can be placed before or after any textual comment that may be present using the context menu or a keyboard shortcut.

![image](https://github.com/user-attachments/assets/0170d16e-8d5b-4616-904e-1af4f21d46ed)

Once inserted the context menu will change to allow inverting the diagram (so that the black pieces are at the bottom) or swapping with the textual comment.

![image](https://github.com/user-attachments/assets/8719fc2d-ee8a-42ce-8079-3e69ffe0b72f)


* **Reworked game references. Introduced chapter references**

The previous approach with references being merely marked in a comment and edited via a separate dialog, was deemed inconvenient. Now, the games' titles (white and black players' names) are shown as a clickable link to the referenced game.

![image](https://github.com/user-attachments/assets/4c914ff1-b77e-4ad1-adb1-c0fb4fa12acc)

Chapter references have been implemented in a similar manner. Both Game and Chapter references are now set in the annotations dialog.

![image](https://github.com/user-attachments/assets/e1cab899-737c-4f25-8b9e-18cfa57c5f72)


* **Insert null moves**

In some situations, e.g. illustrating a threat while commenting a game, it may be useful to skip a move for one side and thus play 2 moves for the same side. The empty move will be marked with `---` 

<img src="https://github.com/user-attachments/assets/3d995775-4b8d-49bc-9abf-591699e5dcad" Width=200 />

Use context menu item `Enter null move`.

* **A new line for a comment on the main line**

By default, a comment on a move in the main line will be shown on a separate line. The previous behavior can be restored via the `Application Options` dialog.


## Version 1.9.0
July 2024

### New Features
* **Engine Lines and Evaluation Chart can be displayed simultaneously**

![image](https://github.com/user-attachments/assets/ac6f47c5-3f61-4d0a-9945-25bfea843d7c)

In earlier versions only one or the other could be shown at a time.

* **Export to RTF**

This new feature is released as Beta in this version. Invoked from the main menu `File -> Export as RTF`

* **Re-worked automated blunder detection**

It is now less visually intrusive (no bold red question marks) and includes the engine's best move at the point the blunder was made.

![image](https://github.com/user-attachments/assets/cbf86295-55d8-4b75-ba96-4f798282c408)

* **No evaluation overwrite mode**

Under some circumstances, the user may want to run the engine and see its lines but may not want to have the evaluations updated in the Scoresheet view (e.g. because those evaluations were were carefully worked out previously).  The user can select "Do not update position evaluations" from the Scoresheet's context menu, or press `CTRL-K`.  The engine toggle will turn gray.

* **Quasi-Dark Mode**

Main views (but not dialogs) can be switched to the Dark Mode via `View -> Dark Mode` in the main menu.

* **Re-worked Exit from Training**

Depending on far the training went, exiting it may need responding to multiple prompts. In this version, some convenient shortcuts are offered. 

If the training extended beyond the lines in the source (Study, Game or Exercise), 3 buttons are shown below the Training tab allowing immediate exit with the preferred option.

![image](https://github.com/user-attachments/assets/1a31d26c-1c41-4478-b990-2e2476852333)

Note that the old method is still available from the context menu. There, the user is prompted to selected exit options. 

* **Manually replacing an engine move in Training**

During a training session, the user may want to revisit a certain position and force the engine to make a particular move. This is now available from the Training's context menu "`Replace engine move`". 

* **Persistent "Show All Solutions" configuration**

In some types of Workbooks/Chapters, we do not want to show "Exercises" with the "solutions" hidden by default. Therefore, in this version, the default can be changed via the main menu's `Chapter -> Show Solutions`.

(Note that the Exercises' context menu's  "Show/Hide All Solutions in Chapter" is different in that it is not persisted between sessions.) 


## Version 1.8.0
April 2024

### New Features
* **Evaluation Chart**

![image](https://github.com/czbar/ChessForge/assets/7270924/8d098df1-f5e2-4d1c-8baa-a54c65061da6)

* **Expand/Collapse lines in the Study View**

![image](https://github.com/czbar/ChessForge/assets/7270924/84ba678b-b5b8-4693-af01-0fe628d1c49b)

* **Warning/Info when undoing workbook operations**

![image](https://github.com/czbar/ChessForge/assets/7270924/e6cc451c-17e0-4134-95c9-444421de8460)

* **Reorder lines at a fork**

![image](https://github.com/czbar/ChessForge/assets/7270924/81cafa7f-cc47-4fbf-ad29-482b22f6727f)

* **Paste PGN from the system clipboard** 

![image](https://github.com/czbar/ChessForge/assets/7270924/7e84545f-ed08-4be3-af6f-45051c4ce8e7)

* **[Private Libraries](https://github.com/czbar/ChessForge/wiki/Online-Libraries#private-library)**
* **Undo for insert/import games/exercises/chapters** 
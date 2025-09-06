It is often useful to determine if a given position has already occurred elsewhere in the Workbook. If it has, Chess Forge can show you exactly where, so you don’t need to duplicate your work. Simply, select the position (red below) and press `F3` or right-click on a move and select `Find Identical Positions` from the menu (green below).

<img src="https://github.com/user-attachments/assets/5a7419f7-3879-4f35-9798-58592e59d3ab" Width=800 />

&nbsp;

If any identical positions are found, Chess Forge opens a window showing the statistics (red below) and a list of those duplicates (pink below):

<img src="https://github.com/user-attachments/assets/f62b330b-41bf-480f-a1d6-4b18dba4a78d" Width=600 />

&nbsp;

In our example, a position was analysed with multiple continuations in Chapter 8, and in Chapter 13 (purple above) the play transposes into the same position. Instead of redoing the analysis, you can use the `Find Identical Positions` function to locate that position in Chapter 8 (green above) and then choose to:

<img src="https://github.com/user-attachments/assets/42d6d269-d733-479e-b888-a6bacd6a1ae7" Width=300 />

&nbsp;

## Copy Main Line

This option (orange above) will insert main line from the identical position in Chapter 8 into Chapter 13 (orange below):

<img src="https://github.com/user-attachments/assets/5a3ede27-b081-43de-9fed-a1d432e04d3e" Width=500 />

&nbsp;

## Copy Variation Tree

This option (yellow above) will insert all lines from the identical position from in Chapter 8 into Chapter 13 (yellow below):

<img src="https://github.com/user-attachments/assets/a06c34dd-3e6e-4751-859b-6fa4a7c4599a" Width=500 />

&nbsp;

## Open View

This option (brown above) will open the identical position in Chapter 8 (brown below):

<img src="https://github.com/user-attachments/assets/6188f46d-c9fe-41ef-803a-1a61156a40e5" Width=500 />

&nbsp;

## Insert an annotation with a Reference to Chapter 8

Open the Annotation editor and populate it as below. For more information on using Annotations see [Chapter References](Annotation-Editor#Chapter-References):

<img src="https://github.com/user-attachments/assets/e7a2825e-d55c-4c17-adec-1639a08a3113" Width=500 />

&nbsp;




The system will insert all lines from identical position in chapter 8 (yellow below):

, so that if you later encounter the position while working through Chapter 13, you can simply follow the link to Chapter 8 and view all the continuations there.

Press F3 or right-click on a move and select Find Identical Positions from the menu. If any identical positions are found, Chess Forge will open a window with the statistics (red below) and a list of those duplicates.

<img src="https://github.com/czbar/ChessForge/assets/110824781/16192fbf-adf1-4cde-8e7b-0e51a5039ffb" Width=800 />

&nbsp;

## Option to Move or Copy Items to a Selected Chapter

When authoring a Workbook, the user may look for identical positions e.g., in order to group them in a single chapter.  To that end, at the top of the dialog, right below the statistics, there are two action links `MOVE` and `COPY` items (green above). When the user clicks either of them, a new dialog will pop up, listing all the duplicate positions in a more concise way:

<img src="https://github.com/czbar/ChessForge/assets/110824781/052a6940-38df-46ce-bc13-4bdaeab16326" Width=800 />

&nbsp;

Now the user can select any items they want, upon which the `Select Chapter` dialog will be shown, allowing the user to select the chapter into which the items should be moved or copied. The user can double click on a chapter or select it and click `OK` to initiate the `Copy/Move` action. Clicking `Create New Chapter` will add a new chapter to the Workbook and place (copy or move) the selected items there.

<img src="https://github.com/czbar/ChessForge/assets/110824781/86d28403-634f-4c2c-99c0-252794c24b8e" Width=400 />

&nbsp;

## Actions Applicable to Individual Items

There are 3 actions that the user can take on any item in the list (purple above):

**Copy and Paste Main Line:**
The moves shown in italics will be copied and pasted at the node from which the dialog was invoked. 

**Copy and Paste Variation Tree:**
This will copy and paste not just the moves shown in italics but also all sub-variations that may be there. 
Once copied, the moves can be pasted in any other view. For example, you may wish to streamline your Workbook by identifying related lines and placing them together in one place.

**Open View:**
Clicking this option will open the view from which the displayed line is coming.      


This dialog identifies duplicates in your workbook and shows them in a convenient form for you to choose which to delete and which to keep. A duplicate is a game or an exercise that has the players' names as well as the main text line identical to another game or exercise. 

You can easily end up with duplicates in your workbook if you import multiple times from the same source or download your games multiple times from the Web.

Typically, you want to keep one copy and delete the others.

![image](https://github.com/czbar/ChessForge/assets/7270924/8721db2b-446e-4599-82cc-390c3ade449b)

Chess Forge makes a guess at which item in each set of duplicates you want to keep and deselects those items in the dialog's list. If you do nothing with the list, and simply click Delete, the selected items will be deleted and one copy from each duplicate set will be kept.

Naturally, you may change the selections as you wish. Remember that the selected items will be deleted and the unselected ones will be kept. As always in Chess Forge, if you delete more than you wanted, invoke `Undo` (CTRL-Z)
 
How does Chess Forge initially determine the item in the duplicate set that you probably don't want to delete? If the items are identical, it will be the earliest item found in the workbook in terms of its chapter number and position on the chapter's list. Otherwise, the program will compare the number of moves, number of comments and finally the number of engine evaluations. The assumption is that the item with more extra info inside it was likely edited/analyzed and is the one you want to keep. 
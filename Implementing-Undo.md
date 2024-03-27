# Workbook Operations

This is an example of how to implement `Undo` for a new Workbook operation. We will implement Undo for `Copy and Move Articles between Chapters`.

Note that implementing Undo for Edit operations is analogous but using `EditOperations`, `EditOperationsManager` etc.  

## Step 1: Add New Operation Type 

Insert a new operation type enum in `WorkbookOperations.cs`:

![image](https://github.com/czbar/ChessForge/assets/7270924/7949c641-d38d-4916-b29c-f58c5478cce7)

## Step 2: Create an Undo operation

At the point where the Copy/Move operation takes place:
1. Collect the necessary data.
2. Call the suitable `WorkbookOperation` constructor to create an operation instance. 
3. Push the created instance on the `OpsManager's` stack.

![image](https://github.com/czbar/ChessForge/assets/7270924/a094936b-0d09-46fd-8361-f4a24743fa1f)

## Step 3: Implement the Undo method

Naturally, the undo method for each operation is custom implemented and the code can be placed anywhere. It must be invoked from the `Undo()` method in `WorkbookOperationsManager.cs`. The custom undo method will be called with the operation's data saved when the operation was executed, for example:

![image](https://github.com/czbar/ChessForge/assets/7270924/57af1917-3f8b-44b5-8409-08ef92fba137)

Implementation of the `UndoMoveArticles()` and `UndoCopyArticles()` methods will cast the second parameter to `List<ArticleListItem>` which is the type of object that was stored with the oparation when Undo data was collected in step 1.

## Step 4: Add postprocessing

If required, postprocessing logic can be added to the `UndoWorkbookOperation()` method in `MainWindowMenuEvents.cs`

![image](https://github.com/czbar/ChessForge/assets/7270924/9d29f227-b294-4108-b40f-adfc4de88aba)

## Step 5: Reflect the operation in Confirm Undo

Edit the ConfirmUndoDialog.cs to handle the Undo notification appropriately.

# Tree Edit Operations

Implementing `Undo` for Tree Edit operations is analogous to that of Workbook ones.

Note that there is no `Confirm Undo` in Edit Operations as it is considered safe. The user operates within a view where the Undo would apply and can see all that's happening thus will not get surprised by the Undo action.

## Step 1: Add New Operation Type 

Insert a new operation type enum in `EditOperations.cs`:

![image](https://github.com/czbar/ChessForge/assets/7270924/e176fb80-f9c1-49be-8507-ab89cd93f1d7)


## Step 2: Create an Undo operation

At the point where the operation takes place:
1. Collect the necessary data.
2. Call the suitable `EditOperation` constructor to create an operation instance. 
3. Push the created instance on the `OpsManager's` stack.

![image](https://github.com/czbar/ChessForge/assets/7270924/514afce9-23fb-4d5e-bd35-2783c58de354)

## Step 3: Implement the Undo method

The undo method for each operation is custom implemented and the code can be placed anywhere. It must be invoked from the `Undo()` method in `EditOperationsManager.cs`. The custom undo method will be called with the operation's data saved when the operation was executed, for example:

![image](https://github.com/czbar/ChessForge/assets/7270924/7c17daba-5951-4df3-ac02-03dd37680727)

Implementation of the `UndoMoveArticles()` and `UndoCopyArticles()` methods will cast the second parameter to `List<ArticleListItem>` which is the type of object that was stored with the oparation when Undo data was collected in step 1.

## Step 4: Add postprocessing

If any special postprocessing is required (beyond refreshing the view), it can be added in `UndoTreeEditOperation()` method in `MainWindowMenuEvents.cs`

![image](https://github.com/czbar/ChessForge/assets/7270924/21d35c0f-8bd7-4351-81d9-5f1b1a316a2e)



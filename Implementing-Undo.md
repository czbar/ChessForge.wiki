# Workbook Operations

This is an example of how to implement Undo for a Workbook operation. We will implement Undo for `Copy and Move Articles between Chapters`.

## Step 1: Add New Operation Type 

Insert a new operation type enums in `WorkbookOperations.cs`:

![image](https://github.com/czbar/ChessForge/assets/7270924/7949c641-d38d-4916-b29c-f58c5478cce7)

## Step 2: Create an Undo operation

At the point where the Copy/Move operation takes place:
1. Collect the necessary data.
2. Call the suitable `WorkbookOperation` constructor to create an operation instance. 
3. Push the created instance on the `OpsManager's` stack.

![image](https://github.com/czbar/ChessForge/assets/7270924/a094936b-0d09-46fd-8361-f4a24743fa1f)

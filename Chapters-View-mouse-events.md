# Terminology

`Active Chapter` - the currently selected chapter, shown bolded in the view. There is always one Active Chapter in the view.

`Entity Type` - in the context of this document, `entity type` means `Model Game` or `Exercise`.  A single game or exercise will be referred to as `entity`.

`Active Entity` - refers to the entity marked as Active. If there is at least one entity of a given type, there will should be one marked as Active. The program will mark the first one as Active if there was no selection made by the user.

Note: we want to handle the case where there is no Active entity, though.  The logic in the future may change and we want to avoid "legacy" bugs. 
  

# Events on Model Game or Exercise entities

## Mouse Left Button Down

### If the event occurs within the Active Chapter

If neither SHIFT nor CTRL keys are held.
* Any stored multi-selections will be cleared.
* The Active Index for the entity type will be changed to the clicked entity. It will be bolded in the view and no other entities of the same type will be bolded. The program will open the View Tab appropriate for the selected entity (i.e. Games Tab or Exercises Tab).

If the CTRL key is held
* The Active Entity will not change (unless there was none in which case the clicked entity will be marked Active).
* The clicked entity will be added to the multi-selection list. 

If the SHIFT key is held
* The Active Index for the entity type will not change (unless there was none in which case the clicked entity will be marked Active).
* All entities between the Active Entity and the clicked entity will be added to the multi-selection list.


### If the event occurs within a Non-Active Chapter

The clicked Chapter will now become Active and the previously Active Chapter will be de-activated. The bolding in the view will change accordingly.

All multi-selections will be cleared.

The clicked entity will be selected as Active.

If neither SHIFT nor CTRL keys are held.
* Any stored multi-selections will be cleared.
* The Active Index for the entity type will be changed to the clicked entity. It will be bolded in the view and no other entities of the same type will be bolded. The program will open the View Tab appropriate for the selected entity (i.e. Games Tab or Exercises Tab).

If the CTRL key is held
* The Active Entity will not change (unless there was none in which case the clicked entity will be marked Active).
* The clicked entity will be added to the multi-selection list. 

If the SHIFT key is held
* The Active Index for the entity type will not change (unless there was none in which case the clicked entity will be marked Active).
* All entities between the Active Entity and the clicked entity will be added to the multi-selection list.

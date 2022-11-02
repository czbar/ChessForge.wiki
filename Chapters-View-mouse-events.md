# Terminology

`Active Chapter` - the currently selected chapter, shown bolded in the view. There is always one Active Chapter in the view.

`Entity Type` - in the context of this document, `entity type` means `Model Game` or `Exercise`.  A single game or exercise will be referred to as `entity`.

`Active Entity` - refers to the entity marked as Active. If there is at least one entity of a given type, there should be one marked as Active within the Entity Group i.e. one among Games and one among Exercises. The program will mark the first one as Active if there was no selection made by the user. 

Note: we want to handle the case where there is no Active entity, though.  The logic in the future may change and we want to avoid "legacy" bugs. 
  
# Events on Model Game or Exercise entities

## Mouse Left Button Down

The type of clicked entity (Game or Exercise) will be saved in a variable.

### If the event occurs within the Active Chapter

Mouse Drag Process will be marked as started for the clicked entity.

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

* The clicked Chapter will now become Active and the previously Active Chapter will be de-activated. The bolding in the view will change accordingly.
* All multi-selections will be cleared.
* The clicked entity will be selected as Active Entity.

If neither SHIFT nor CTRL keys are held.
* The Active Index for the entity type will be changed to the clicked entity. It will be bolded in the view and no other entities of the same type will be bolded. The program will open the View Tab appropriate for the selected entity (i.e. Games Tab or Exercises Tab).

If the CTRL key is held
* The clicked entity will be added to the multi-selection list. 

If the SHIFT key is held
* The clicked entity will be added to the multi-selection list. 

## Mouse Left Button Up

If the event occurred over an entity of a different type than the last Mouse Left Button Down event, all multi-selections will be cleared, and view will be restored to the state from before the last Mouse Left Button Down event.

Otherwise:

If the `Mouse Drag Process` was `Started`:
* The Active entity and all entities from the multi-select list will be moved to the clicked chapter or inserted in front of the entity under the Mouse Up event.

If the `Mouse Drag Process` was not `Started`:

If the event occurred over the last left-clicked entity, the view appropriate for the type of the clicked entity (i.e. the Games Tab or the Exercises Tab) will open.

If the event occurred over another entity it will be ignored. Multi-selection will be cleared.

The `Mouse Drag Process` will be marked as `Started` for the clicked entity.


## Mouse Move

If `Mouse Left Button` is not pressed, the Mouse Drag Process will be marked as `Stopped`.

## Mouse Leave

The Mouse Drag Process will be marked as `Stopped`. All multi-selections will be cleared, and view will be restored to the state from before the last Mouse Left Button Down event.


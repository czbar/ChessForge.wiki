# Terminology

`Active Chapter` - the currently selected chapter, shown bolded in the view. There is always one Active Chapter in the Chapters View.

`Entity Type` - in the context of this document, `entity type` means `Model Game` or `Exercise`.  A single game or exercise will be referred to as `entity`.

`Active Entity` - refers to the entity marked as Active. If there is at least one entity of a given type, there should be one marked as Active within the Entity Group i.e. one among the Games and one among the Exercises. The program will mark the first entity as Active if there was no previous selection made by the user. 

(Note: we do want to handle the case where there is no Active entity, though.  The logic in the future may change and we want to avoid future "legacy" bugs.) 

**Bolding** - only entities in the Active Chapter can be bolded.  The Active Entity (both for Games and Exercises) will be shown bolded as well as all entities on the current (transient) multi-selection list. 
  
# Events on Model Game or Exercise entities

## Mouse Left Button Down

The reference to the clicked entity will be saved as it will be checked against the entity over which the Mouse Left Button Up will occur.

### If the event occurs within the Active Chapter

The `Mouse Drag Process` will be marked as `started` for the clicked entity.

If neither SHIFT nor CTRL keys are held:
* Any stored multi-selections will be cleared.
* The Active Entity will change to the clicked entity. 

If the CTRL key is held:
* The Active Entity will not change (unless there was none in which case the clicked entity will become Active).
* The clicked entity will be added to the multi-selection list.

If the SHIFT key is held:
* The Active Entity will not change (unless there was none in which case the clicked entity will become Active).
* All entities between the Active Entity and the clicked entity will be added to the multi-selection list.

### If the event occurs within a Non-Active Chapter

* The clicked Chapter will now become Active and the previously Active Chapter will be de-activated. 
* All multi-selections will be cleared.
* The clicked entity will be selected as Active Entity.

If neither SHIFT nor CTRL keys are held.
* The Active Entity will be changed to the clicked entity. 

If the CTRL key is held
* The clicked entity will be added to the multi-selection list. 

If the SHIFT key is held
* The entities between the Active Entity and the clicked entity will be added to the multi-selection list. 

## Mouse Left Button Up

If the event occurred over an entity of a different type than the last Mouse Left Button Down event, all multi-selections will be cleared, and the view will be restored to the state from before the last Mouse Left Button Down event. The `Mouse Drag Process` will be marked as `Stopped`.

Otherwise:

If the `Mouse Drag Process` was `Started`:
* If the Mouse Button Up event occurred in a non-Active chapter, the Active entity and all entities from the multi-select list will be moved to the chapter over which the event occurred. Note that the Active Chapter will not change. The "source" chapter will remain Active.
* If the Mouse Button Up event occurred in the Active Chapter, the Active entity and all entities from the multi-select list will be inserted in front of the entity over which the Mouse Button Up event occurred.

If the `Mouse Drag Process` was not `Started`:
* If the event occurred over the last left-clicked entity, the view appropriate for the type of the clicked entity (i.e. the Games Tab or the Exercises Tab) will open.
* If the event occurred over another entity it will be ignored. Multi-selection will be cleared.

The `Mouse Drag Process` will be marked as `Stopped`.


## Mouse Move

If `Mouse Left Button` is not pressed, the Mouse Drag Process will be marked as `Stopped`.

## Mouse Leave

The Mouse Drag Process will be marked as `Stopped`. All multi-selections will be cleared, and the view will be restored to the state from before the last Mouse Left Button Down event.


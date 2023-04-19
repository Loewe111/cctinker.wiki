# Basic functions

## Functions:

* [cctinker:new](#cctinkernew-termobject)
* [screenObject:loop](#screenobjectloop)
* [screenObject:stopLoop](#screenobjectstoploop)
* [screenObject:exit](#screenobjectexit)
* [screenObject:clear](#screenobjectclear)
* [screenObject:remove](#screenobjectremovewidgetobject-or-widgetid)

## `cctinker:new( termObject )`
**Description:** creates a new screen object

**Parameters:** `termObject` - the terminal object to use

**Returns:** a new screen object (refered as `screenObject` in this documentation)

## `screenObject:loop()`
**Description:** starts the event loop

**Parameters:** none

**Returns:** nothing

## `screenObject:stopLoop()`
**Description:** stops the event loop

**Parameters:** none

**Returns:** nothing

## `screenObject:exit()`
**Description:** exits the event loop and clears the screen

**Parameters:** none

**Returns:** nothing

## `screenObject:clear()`
**Description:** clears the screen, removing all widgets

**Parameters:** none

**Returns:** nothing

## `screenObject:remove(widgetObject or widgetID)`
**Description:** removes a widget from the screen

**Parameters:** `widgetObject` - the widget object to remove **or** `widgetID` - the ID of the widget to remove

**Returns:** nothing

## `screenObject:getObjects()`
**Description:** returns a table containing all widget objects

**Parameters:** none

**Returns:** a table containing all widget objects

## `screenObject:setObjects(objects)`
**Description:** sets the widget objects

**Parameters:** `objects` - a table containing all widget objects

**Returns:** nothing
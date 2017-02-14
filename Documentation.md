# Global





* * *

## Class: GridPartition
Creates a new GridPartition object.

### GridPartition.add(entity) 

Adds an entity to the grid.

**Parameters**

**entity**: `Object`, The entity to add to the grid.


### GridPartition.addAll(entities) 

Adds multiple entities to the grid.

**Parameters**

**entities**: `Array`, An array of entities to add to the grid.


### GridPartition.clear() 

Clears the grid of all entities.


### GridPartition.getCell(cellX, cellY) 

Gets an array of entities belonging to the [cellX, cellY] cell in
the grid.

**Parameters**

**cellX**: `number`, The grid's x-coordinate.

**cellY**: `number`, The grid's y-coordinate.

**Returns**: `Array`, An array of entities belonging to this cell.

### GridPartition.getCellByWorldCoord(posX, posY) 

Gets an array of entities belonging to the same cell as the
x and y position from the world-space. This maps the input
world-space co-ordinate to the corresponding grid cell.

**Parameters**

**posX**: `number`, The query x-position.

**posY**: `number`, The query y-position.

**Returns**: `Array`, - An array of entities belonging to the same cell.

### GridPartition.getNeighbourhood(cellX, cellY, radius, wrap) 

Return the entities belonging to the cell at [cellX, cellY], and those belonging
to the cells that are ``radius`` distance. The wrapping parameter determines whether or
not the search should look on the opposite side of the grid space if the search radius
falls "outside" the grid.

**Parameters**

**cellX**: `number`, The grid's x-coordinate.

**cellY**: `number`, The grid's y-coordinate.

**radius**: `number`, The search radius. Default 1. Negative
                         input will just default to 0.

**wrap**: `boolean`, Whether or not to wrap the search radius around the space.

**Returns**: `Array`, - An array of entities belonging to the search neighbourhood. Default true.

### GridPartition.getNeighbourhoodByWorldCoord(posX, posY, radius, wrap) 

Given a world-space x, y co-ordinate, find all neighbours belonging to neighbouring grids.
See getNeighbourhood.

**Parameters**

**posX**: `number`, The grid's x-coordinate.

**posY**: `number`, The grid's y-coordinate.

**radius**: `number`, The search radius.

**wrap**: `boolean`, Whether or not to wrap the search radius around the space.

**Returns**: `Array`, - An array of entities belonging to the search neighbourhood.

### GridPartition.update(entity) 

Update the cell an entity belongs to if its world-space co-ordinates have changed.

**Parameters**

**entity**: `Object`, The entity to update.

**Returns**: `boolean`, - True if an update was successful.

### GridPartition.updateAll(entities) 

Update the cells for multiple entities.

**Parameters**

**entities**: `Array`, An array of entities to update.


### GridPartition.remove(entity) 

Remove an entity from the grid.

**Parameters**

**entity**: , Remove an entity from the grid.

**Returns**: `boolean`

### GridPartition.x(_) 

Set a custom x coordinate accessor for the entities.
This defaults to the x property of the entity.

**Parameters**

**_**: `function`, A function returning the x-coordinate for the entity.

**Returns**: `GridPartition`, - Returns this GridPartition.

### GridPartition.y(_) 

Set a custom y coordinate accessor for the entities.
This defaults to the y property of the entity.

**Parameters**

**_**: `function`, A function returning the y-coordinate for the entity.

**Returns**: `GridPartition`, - Returns this GridPartition.



* * *











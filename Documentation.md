# Simplify Mapping

## Mapping
All of the following sections are related to the `mapping` class, which is the
primary object used for mapping out the world. It can be required via:
  
```lua
local mapping = require "mapping"
```

### `mapping.new`
```lua
mapping.new(name: string): Map
```
Creates a new map object with the given name, and returns it.

### `mapping.load`
```lua
mapping.load(file: string): Map
Map:load(file: string): Map
```
Loads a map from a file. This can be used with `:` syntax on already-created
map objects, or as a standalone function.

### `Map:save`
```lua
Map:save(file: string)
```
Saves the map to a file. This method can only be called on a map object.

If the map becomes too large for one file, this function will automatically
split the map into multiple files, searching for attached drives to save to if
the main drive is full. This behaviour can be changed, see [file_io](#File-Handling)
for more information.

### `Map:set_size`
```lua
Map:set_size(x: number, y: number, z: number)
```
Sets the size of the map to the given dimensions. This is a destructive
resizing, and will remove all data from the map.

This method sets the size of the map in both the positive and negative
directions, so if you wanted a map from -100 to 100, you would call
`Map:set_size(100, 100, 100)`.

### `Map:get_size`
```lua
Map:get_size(): number, number, number
```
Returns the size of the map in each dimension.

### `Map:set_origin`
```lua
Map:set_origin(x: number, y: number, z: number)
```
Sets the origin of the map to the given position. This is useful for
translating real-world coordinates to map coordinates. For example, if you
set the origin to `2000, 100, 4000`, then the position `2000, 100, 4000`
will translate to `0, 0, 0` internally in the map. This allows you to work with
high values for X/Y/Z coordinates, without having to resize the map to
accommodate them.

### `Map:get_origin`
```lua
Map:get_origin(): number, number, number
```
Returns the origin of the map.

### `Map:set_block`
```lua
Map:set_block(x: number, y: number, z: number, block: BlockState)
```
Sets the block at the given position to the given block state. This is the
primary method for adding data to the map.

#### `BlockState`
BlockState can be required by calling 
```lua
local BlockState = require "mapping.block_state"
```
It is a simple enum that contains the following values:
- `BlockState.EMPTY = 0`
- `BlockState.SOLID = 1`
- `BlockState.UNKNOWN = 2`

### `Map:set_run`
```lua
Map:set_run(x: number, y: number, z: number, length: number, block: BlockState)
```
Sets a 'run' of blocks to the given block state. A run is a series of blocks
that are all the same type, and are adjacent to each other, along the Z axis.
This is useful for setting large areas of the map to the same block state.

### `Map:get_block`
```lua
Map:get_block(x: number, y: number, z: number): BlockData
```
Returns the block state at the given position.

#### `BlockData`
BlockData is a simple table that contains the following values:
- `BlockData.state: BlockState` - The state of the block at the given position.
- `BlockData.x: number` - The X position of the block.
- `BlockData.y: number` - The Y position of the block.
- `BlockData.z: number` - The Z position of the block.

### `Map:scan`
```lua
Map:scan(x: number, y: number, z: number): boolean
```
Scans the area around the selected scanner, and adds the data to the map. This
method requires a scanner to be attached to the computer, and the scanner to be
set up. See [scanners](#scanners) for more information.

The x, y, and z values are the position that the scan originated from.

### `Map:turtle_scan`
```lua
Map:turtle_scan(x: number, y: number, z: number, facing: number)
```
Scans the area around the turtle, and adds the data to the map. This method
requires a turtle. The x, y, and z values are the position that the scan
originated from, and the facing value is the direction that the turtle is facing
(0: north, 1: east, 2: south, 3: west).

### `Map:volume()`
```lua
Map:volume(): number
```
Returns the total volume of the map.

## File Handling
The `file_io` class is used for reading and writing data to files. It is used
internally by the `mapping` class, but can be used manually to change the way
files are read and written.

It can be required by calling:
```lua
local file_io = require "mapping.file_io"
```

### `file_io.save_map`
```lua
file_io.save_map(map: Map, file_iterator: nil|fun(last_name: string, last_index: number): string): boolean, string?
```
```diff
====================================================================
@@                            WARNING                             @@
====================================================================
- The above definition is the planned definition for the function! -
-             The current actual definition is below.              -
-               **This WILL change in the future!**                -
====================================================================
```
```lua
file_io.save_map(path: string, map: Map): boolean, string?
```
Saves the given map to the given path. If the map becomes too large for one
file, this function will automatically split the map into multiple files using
the given file iterator. If the file iterator is not provided, the default file
iterator will be used.

**Multi-file maps do not currently work!**

### `file_io.load_map`
```lua
file_io.load_map(path: string, map: Map)
```
Loads the map from the given path into the given map. This function will
automatically load all files in a multi-file map.

**Multifile maps do not currently work, but this function will still load the**
**first file in a multifile map.**

### `file_io.file_iterators`
The file iterators are used to determine which file comes next in a multi-file
map. All file iterators are functions that take a path, and return a function
that takes the last file name and index, and returns the next file name.

#### `file_io.file_iterators.default`
```lua
file_io.file_iterators.default(path: string): fun(last_name: string, last_index: number): string
```

The default file iterator iterate like so:
1. "path.ccsmap"
2. "path_1.ccsmap"
3. "path_2.ccsmap"
4. (repeat until current drive is out of space)
5. "disk/path.ccsmap"
6. "disk/path_1.ccsmap"
7. "disk/path_2.ccsmap"
8. (repeat until all drives are out of space)

#### `file_io.file_iterators.from_list`
```lua
file_io.file_iterators.from_list(list: table): fun(last_name: string, last_index: number): string
```

The from_list file iterator takes a list of file names, and iterates through
them in order. If the list runs out of names, it will throw an error.

## `scanners`
The `scanners` class is used for setting up and using scanners to scan the world
and add data to the map. This class can automatically determine if Plethora or
Advanced Peripherals is installed, and use the appropriate scanner.

You can require the scanners class to use it by calling:
```lua
local scanners = require "mapping.scanners"
```

It is a requirement to [setup](#scanners.setup) the scanners before using them.

### `scanners.setup`
```lua
scanners.setup(): boolean, string?
```
Sets up the scanners for use. This method will automatically determine if
Plethora or Advanced Peripherals is installed, and use the appropriate scanner.

If no scanners are found, this method will return false, and an error message.

**

### `scanners.is_setup`
```lua
scanners.is_setup(): boolean
```
Returns whether the scanners are set up and ready for use.

### `scanners.select_scanner`
```lua
scanners.select_scanner(scanner: string): boolean
```
Manually selects the scanner to use. This method will return false if the
selected scanner is not available.

### `scanners.get_selected_scanner`
```lua
scanners.get_selected_scanner(): string?
```
Returns the currently selected scanner, or nil if no scanner is selected.

### `scanners.scan_into`
```lua
scanners.scan_into(map: Map, x: number, y: number, z: number)
```
Scans the area around the selected scanner, and adds the data to the given map.

The x, y, and z values are the position that the scan originated from.

### `scanners.turtle_scan_into`
```lua
scanners.turtle_scan_into(map: Map, x: number, y: number, z: number, facing: number)
```
Scans the area around the turtle, and adds the data to the map. This method
requires a turtle. The x, y, and z values are the position that the scan
originated from, and the facing value is the direction that the turtle is facing
(0: north, 1: east, 2: south, 3: west).

## `block_movement`
The `block_movement` table can be required by calling:
```lua
local block_movement = require "mapping.block_movement"
```

The block movement table is simply a lookup table that contains blocks that the
turtle can move through. It is used by the scanner to determine if a block is
solid or not. You can add values to this table to have the scanner treat
additional blocks as air.

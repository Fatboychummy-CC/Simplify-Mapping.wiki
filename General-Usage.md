# Importing
To import the program, use `require` as with any other library.

```lua
local mapping = require "mapping"
```

# Mapping

## Creation
You can create a new map by calling `mapping.new(...)`, this will return your
map object.

```lua
local map = mapping.new("Overworld")
```

## Resizing
By default, the map is 0x0x0. This isn't totally helpful, so you can resize it
to any size. Do note, however, that the save format can only save up to
65535x65535x65535 blocks (which is a lot already). When resizing, note that this
resizes both into the positive and the negative, so if you tell the map to
resize to 100x100x100, it will resize to be from -100,-100,-100 to 100,100,100.

```lua
map:set_size(100, 100, 100)
```

## Setting map origin
You can set the map origin to easily work with real-world coordinates, without
worrying about the map getting too big. For example, you can set the origin of
`2000, 100, 4000`, and the position `2000, 100, 4000` will translate to
`0, 0, 0` internally in the map.
```lua
map:set_origin(2000, 100, 4000)
```

## Adding information to the map
There are two ways to add information to the map. The first way is to manually
insert data via `map:set_block(...)`, or you can scan directly via either
[Advanced Peripherals'](https://www.curseforge.com/minecraft/mc-mods/advanced-peripherals)
Geoscanner, or via [Plethora's](https://www.curseforge.com/minecraft/mc-mods/plethora-peripherals)
Block Scanner (currently untested). The latter is much simpler, as it requires
only setting up the scanners and calling the scan method.

**Note: Setting up the scanners requires either one of the aforementioned**
**scanners to be available as a peripheral.**

### Scanning
```lua
-- Scanner setup: Import scanners
local scanners = require "mapping.scanners"

-- Setup
local ok, err = scanners.setup()

if ok then
  map:scan(0, 0, 0)
end
```
The values passed to `map:scan()` are the position that the scan originated
from.

### Manual insertion
```lua
map:set_block(10, 20, 30, mapping.BlockState.SOLID) -- mark the block at 10, 20, 30 as solid (i.e: nothing can go through this)
map:set_block(30, 20, 10, mapping.BlockState.EMPTY) -- mark the block at 30, 20, 10 as empty (i.e: can move through this)

map:set_run(10, 20, 31, 9, mapping.BlockState.EMPTY) -- mark the blocks from (10,20,31) to (10,20,40) as empty.
```

## Saving/Loading
Saving and loading is as simple as calling `map:save()` or `mapping.load()`. The
file extension used should be `.ccsmap` to differentiate from other map formats.

The default save system also expects files to end with `.ccsmap`, and may have
issues if the file does not end with this extension.

### Saving
```lua
map:save("/path/to/filename.ccsmap")
```

### Loading
```lua
-- Either...
local map = mapping.load("/path/to/filename.ccsmap")

-- Or...
local map = mapping.new("")
map:load("/path/to/filename.ccsmap")
```
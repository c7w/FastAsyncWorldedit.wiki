## Overview
This page is generated from the source. Click one of the edit buttons below to modify a command class. You will need to find the parts which correspond to the documentation. Command documentation will be consistent with what is available ingame

To view this information ingame use `//help [category|command]`
## Command Syntax     
 - `<arg>` - A required parameter     
 - `[arg]` - An optional parameter     
 - `<arg1|arg2>` - Multiple parameters options     
 - `<arg=value>` - Default or suggested value     
 - `-a` - A command flag e.g. `//<command> -a [flag-value]`
## See also
 - [Masks](https://github.com/c7w/FastAsyncWorldedit/wiki/WorldEdit---FAWE-mask-list)
 - [Patterns](https://github.com/c7w/FastAsyncWorldedit/wiki/WorldEdit-and-FAWE-patterns)
 - [Transforms](https://github.com/c7w/FastAsyncWorldedit/wiki/Transforms)

## Content
Click on a category to go to the list of commands, or `More Info` for detailed descriptions 
 - [`World Edit Commands`](#world-edit-commands-edittop)  (Updating, informational, debug and help commands)
 - [`Utility Commands`](#utility-commands-edittop)  (Various utility commands: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Utilities))
 - [`Region Commands`](#region-commands-edittop)  (Commands that operate on regions: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Region_operations))
 - [`Selection Commands`](#selection-commands-edittop)  (Change your selection points, mode or view info about your selection: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Selection))
 - [`History Commands`](#history-commands-edittop)  (Commands to undo, redo, and clear history: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Features#History))
 - [`Schematic Commands`](#schematic-commands-edittop)  (Commands that work with schematic files)
 - [`Clipboard Commands`](#clipboard-commands-edittop)  (Related commands to copy and pasting blocks: [More Info](https://goo.gl/z2ScQR))
 - [`Generation Commands`](#generation-commands-edittop)  (Create structures and features: [More Info](https://goo.gl/KuLFRW))
 - [`Biome Commands`](#biome-commands-edittop)  (Change, list and inspect biomes)
 - [`Anvil Commands`](#anvil-commands-edittop)  (Manipulate billions of blocks: [More Info](https://github.com/c7w/FastAsyncWorldedit/wiki/Anvil-API))
 - [`Super Pickaxe Commands`](#super-pickaxe-commands-edittop)  (Super-pickaxe commands: [More Info](https://goo.gl/aBtGHo))
 - [`Navigation Commands`](#navigation-commands-edittop)  (Commands for moving the player around: [More Info](https://goo.gl/uQTUiT))
 - [`Snapshot Commands`](#snapshot-commands-edittop)  (List, load and view information related to snapshots)
 - [`Snapshot Util Commands`](#snapshot-util-commands-edittop)  ([More Info](http://wiki.sk89q.com/wiki/WorldEdit/Snapshots))
 - [`Scripting Commands`](#scripting-commands-edittop)  (Run craftscripts: [More Info](https://goo.gl/dHDxLG))
 - [`Chunk Commands`](#chunk-commands-edittop)  ([legacy] Inspect chunks: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Chunk_tools))
 - [`Options Commands`](#options-commands-edittop)  (Player toggles, settings and item info)
 - [`Brush Options Commands`](#brush-options-commands-edittop)  (Tool commands)
 - [`Tool Commands`](#tool-commands-edittop)  (Bind functions to held items: [More Info](https://goo.gl/xPnPxj))
 - [`Brush Commands`](#brush-commands-edittop)  (Commands to build and draw from far away. [More Info](https://git.io/vSPYf))
 - [`/Masks`](#/masks-edittop)  (Help for the various masks. [More Info](https://git.io/v9r4K))
 - [`/Patterns`](#/patterns-edittop)  (Help for the various patterns. [More Info](https://git.io/vSPmA))
 - [`/Transforms`](#/transforms-edittop)  (Help for the various transforms. [More Info](https://git.io/v9KHO))

#### Uncategorized
| Aliases | Permission | flags | Usage |
| --- | --- | --- | --- |
| //cancel | fawe.cancel | | Cancels your current operations |
| /plot replaceall | plots.replaceall | | Replace all blocks in the plot world |
| /plot createfromimage | plots.createfromimage | | Starts world creation from a heightmap image: [More Info](https://github.com/c7w/FastAsyncWorldedit/wiki/CreateFromImage) |

---
### **World Edit Commands** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/WorldEditCommands.java)`|`[`top`](#overview)`]`
> (Updating, informational, debug and help commands)    

---

#### `/we threads `
**权限**： `worldedit.threads`    
**描述**： Print all thread stacks    
#### `/we version `
**描述**： Get WorldEdit/FAWE version    
#### `/we help [<command>]`
**权限**： `worldedit.help`    
**描述**： Displays help for FAWE commands    
#### `/we debugpaste `
**权限**： `worldedit.debugpaste`    
**描述**： Upload debug information to hastebin.com    
#### `/we changelog `
**权限**： `worldedit.changelog`    
**描述**： View the FAWE changelog    
#### `/we reload `
**权限**： `worldedit.reload`    
**描述**： Reload configuration    
#### `/we tz [timezone]`
**描述**： Set your timezone for snapshots    
#### `/we cui `
**描述**： Complete CUI handshake (internal usage)    

---

### **Utility Commands** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/UtilityCommands.java)`|`[`top`](#overview)`]`
> (Various utility commands: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Utilities))    

---

#### `/remove <type> <radius>`
**权限**： `worldedit.remove`    
**描述**： Remove all entities of a type    
#### `//fill <block> <radius> [depth]`
**权限**： `worldedit.fill`    
**描述**： Fill a hole    
#### `//help [<command>]`
**描述**： Displays help for WorldEdit commands    
#### `//drain <radius>`
**权限**： `worldedit.drain`    
**描述**： Drain a pool    
#### `//removenear <block> [size]`
**权限**： `worldedit.removenear`    
**描述**： Remove blocks near you.    
#### `//fillr <block> <radius> [depth]`
**权限**： `worldedit.fill.recursive`    
**描述**： Fill a hole recursively    
#### `//removeabove [size] [height]`
**权限**： `worldedit.removeabove`    
**描述**： Remove blocks above your head.    
#### `//fixlava <radius>`
**权限**： `worldedit.fixlava`    
**描述**： Fix lava to be stationary    
#### `//removebelow [size] [height]`
**权限**： `worldedit.removebelow`    
**描述**： Remove blocks below you.    
#### `//fixwater <radius>`
**权限**： `worldedit.fixwater`    
**描述**： Fix water to be stationary    
#### `//green [radius] [-f]`
**权限**： `worldedit.green`    
**描述**： Greens the area    
#### `//replacenear <size> <from-id> <to-id> [-f]`
**权限**： `worldedit.replacenear`    
**描述**： Replace nearby blocks    
#### `//snow [radius]`
**权限**： `worldedit.snow`    
**描述**： Simulates snow    
#### `/butcher [radius] [-p] [-l] [-a] [-n] [-g] [-b] [-t] [-f] [-r]`
**权限**： `worldedit.butcher`    
**描述**： Kills nearby mobs, based on radius, if none is given uses default in configuration.<br />Flags:<br />  -p also kills pets.<br />  -n also kills NPCs.<br />  -g also kills Golems.<br />  -a also kills animals.<br />  -b also kills ambient mobs.<br />  -t also kills mobs with name tags.<br />  -f compounds all previous flags.<br />  -r also destroys armor stands.<br />  -l currently does nothing.    
#### `//ex [radius]`
**权限**： `worldedit.extinguish`    
**描述**： Extinguish nearby fire    
#### `//thaw [radius]`
**权限**： `worldedit.thaw`    
**描述**： Thaws the area    
#### `//calc <expression>`
**权限**： `worldedit.calc`    
**描述**： Evaluate a mathematical expression    
#### `//confirm `
**描述**： Confirm a command    

---

### **Region Commands** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/RegionCommands.java)`|`[`top`](#overview)`]`
> (Commands that operate on regions: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Region_operations))    

---

#### `//replace [from-mask] <to-pattern> [-f]`
**权限**： `worldedit.region.replace`    
**描述**： Replace all blocks in the selection with another    
#### `//stack [count] [direction] [-s] [-a] [-m]`
**权限**： `worldedit.region.stack`    
**描述**： Repeats the contents of the selection.<br />Flags:<br />  -s shifts the selection to the last stacked copy<br />  -a skips air blocks    
#### `//set [pattern]`
**权限**： `worldedit.region.set`    
**描述**： Set all blocks within selection    
#### `//fall [replace] [-m]`
**权限**： `worldedit.region.fall`    
**描述**： Make the blocks in the selection fall<br />The -m flag will only fall within the vertical selection.    
#### `//faces <block>`
**权限**： `worldedit.region.faces`    
**描述**： Build the walls, ceiling, and floor of a selection    
#### `//center <block>`
**权限**： `worldedit.region.center`    
**描述**： Set the center block(s)    
#### `//hollow [<thickness>[ <block>]]`
**权限**： `worldedit.region.hollow`    
**描述**： Hollows out the object contained in this selection.<br />Optionally fills the hollowed out part with the given block.<br />Thickness is measured in manhattan distance.    
#### `//smooth [iterations] [-n]`
**权限**： `worldedit.region.smoothsnow`    
**描述**： Smooths the elevation in the selection.<br />The -n flag makes it only consider naturally occuring blocks.<br />The -s flag makes it only consider snow.    
#### `//nbtinfo `
**权限**： `worldedit.nbtinfo`    
**描述**： View nbt info for a block    
#### `//setskylight `
**权限**： `worldedit.light.set`    
**描述**： Set sky lighting in a selection    
#### `//line <block> [thickness] [-h]`
**权限**： `worldedit.region.line`    
**描述**： Draws a line segment between cuboid selection corners.<br />Can only be used with cuboid selections.<br />Flags:<br />  -h generates only a shell    
#### `//getlighting `
**权限**： `worldedit.light.fix`    
**描述**： Get the light at a position    
#### `//overlay <block>`
**权限**： `worldedit.region.overlay`    
**描述**： Set a block on top of blocks in the region    
#### `//wea `
**权限**： `fawe.admin`    
**描述**： Bypass region restrictions    
#### `//wer `
**权限**： `fawe.worldeditregion`    
**描述**： Select your current allowed region    
#### `//fixlighting `
**权限**： `worldedit.light.fix`    
**描述**： Get the light at a position    
#### `//removelight `
**权限**： `worldedit.light.remove`    
**描述**： Removing lighting in a selection    
#### `//curve <block> [thickness] [-h]`
**权限**： `worldedit.region.curve`    
**描述**： Draws a spline through selected points.<br />Can only be used with convex polyhedral selections.<br />Flags:<br />  -h generates only a shell    
#### `//naturalize `
**权限**： `worldedit.region.naturalize`    
**描述**： 3 layers of dirt on top then rock below    
#### `//walls <block>`
**权限**： `worldedit.region.walls`    
**描述**： Build the four sides of the selection    
#### `//setblocklight `
**权限**： `worldedit.light.set`    
**描述**： Set block lighting in a selection    
#### `//lay <block>`
**权限**： `worldedit.region.overlay`    
**描述**： Set the top block in the region    
#### `//move [count] [direction] [leave-id] [-s]`
**权限**： `worldedit.region.move`    
**描述**： Moves the contents of the selection.<br />  -s flag shifts the selection to the target location.<br />  -b also copies biomes<br />  -e ignores entities<br />  -a ignores air<br />Optionally fills the old location with <leave-id>.    
#### `//forest [type] [density]`
**权限**： `worldedit.region.forest`    
**描述**： Make a forest within the region    
#### `//flora [density]`
**权限**： `worldedit.region.flora`    
**描述**： Make flora within the region    
#### `//deform <expression> [-r] [-o]`
**权限**： `worldedit.region.deform`    
**描述**： Deforms a selected region with an expression<br />The expression is executed for each block and is expected<br />to modify the variables x, y and z to point to a new block<br />to fetch. See also tinyurl.com/wesyntax.    
#### `//regen [biome] [seed]`
**权限**： `worldedit.regen`    
**描述**： Regenerates the contents of the current selection.<br />This command might affect things outside the selection,<br />if they are within the same chunk.    

---

### **Selection Commands** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/SelectionCommands.java)`|`[`top`](#overview)`]`
> (Change your selection points, mode or view info about your selection: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Selection))    

---

#### `//count <block> [-d]`
**权限**： `worldedit.analysis.count`    
**描述**： Counts the number of a certain type of block    
#### `//size  [-c]`
**权限**： `worldedit.selection.size`    
**描述**： Get information about the selection    
#### `//expand <amount> [reverse-amount] <direction>`
**权限**： `worldedit.selection.expand`    
**描述**： Expand the selection area    
#### `//shift <amount> [direction]`
**权限**： `worldedit.selection.shift`    
**描述**： Shift the selection area    
#### `//sel [cuboid|extend|poly|ellipsoid|sphere|cyl|convex] [-d]`
**描述**： Choose a region selector    
#### `//contract <amount> [reverse-amount] [direction]`
**权限**： `worldedit.selection.contract`    
**描述**： Contract the selection area    
#### `//pos1 [coordinates]`
**权限**： `worldedit.selection.pos`    
**描述**： Set position 1    
#### `//pos2 [coordinates]`
**权限**： `worldedit.selection.pos`    
**描述**： Set position 2    
#### `//chunk [x,z coordinates] [-s] [-c]`
**权限**： `worldedit.selection.chunk`    
**描述**： Set the selection to the chunk you are currently in.<br />With the -s flag, your current selection is expanded<br />to encompass all chunks that are part of it.<br /><br />Specifying coordinates will use those instead of your<br />current position. Use -c to specify chunk coordinates,<br />otherwise full coordinates will be implied.<br />(for example, the coordinates 5,5 are the same as -c 0,0)    
#### `//hpos1 `
**权限**： `worldedit.selection.hpos`    
**描述**： Set position 1 to targeted block    
#### `//wand `
**权限**： `worldedit.wand`    
**描述**： Get the wand object    
#### `/toggleeditwand `
**权限**： `worldedit.wand.toggle`    
**描述**： Toggle functionality of the edit wand    
#### `//hpos2 `
**权限**： `worldedit.selection.hpos`    
**描述**： Set position 2 to targeted block    
#### `//outset <amount> [-h] [-v]`
**权限**： `worldedit.selection.outset`    
**描述**： Expands the selection by the given amount in all directions.<br />Flags:<br />  -h only expand horizontally<br />  -v only expand vertically    
#### `//distr  [-c] [-d]`
**权限**： `worldedit.analysis.distr`    
**描述**： Gets the distribution of blocks in the selection.<br />The -c flag gets the distribution of your clipboard.<br />The -d flag separates blocks by data    
#### `//inset <amount> [-h] [-v]`
**权限**： `worldedit.selection.inset`    
**描述**： Contracts the selection by the given amount in all directions.<br />Flags:<br />  -h only contract horizontally<br />  -v only contract vertically    

---

### **History Commands** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/HistoryCommands.java)`|`[`top`](#overview)`]`
> (Commands to undo, redo, and clear history: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Features#History))    

---

#### `//redo [times] [player]`
**权限**： `worldedit.history.redo`    
**描述**： Redoes the last action (from history)    
#### `//clearhistory `
**权限**： `worldedit.history.clear`    
**描述**： Clear your history    
#### `//undo [times] [player]`
**权限**： `worldedit.history.undo`    
**描述**： Undoes the last action    
#### `//frb <user=Empire92> <radius=5> <time=3d4h>`
**权限**： `worldedit.history.rollback`    
**描述**： Undo a specific edit.  - The time uses s, m, h, d, y.<br /> - Import from disk: /frb #import    

---

### **Schematic Commands** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/SchematicCommands.java)`|`[`top`](#overview)`]`
> (Commands that work with schematic files)    

---

#### `/schematic load [<format>] <filename>`
**权限**： `worldedit.clipboard.load`, `worldedit.schematic.load`, `worldedit.schematic.upload`, `worldedit.schematic.load.other`    
**描述**： Load a schematic into your clipboard    
#### `/schematic delete <filename>`
**权限**： `worldedit.schematic.delete`    
**描述**： Delete a schematic from the schematic list    
#### `/schematic list [mine|<filter>] [page=1] [-d] [-n] [-p]`
**权限**： `worldedit.schematic.list`    
**描述**： List all schematics in the schematics directory<br /> -p <page> prints the requested page<br /> -f <format> restricts by format    
#### `/schematic save [<format>] <filename>`
**权限**： `worldedit.clipboard.save`, `worldedit.schematic.save`, `worldedit.schematic.save.other`    
**描述**： Save a schematic into your clipboard    
#### `/schematic remap `
**权限**： `worldedit.schematic.remap`    
**描述**： Remap a clipboard between MCPE/PC values    
#### `/schematic formats `
**权限**： `worldedit.schematic.formats`    
**描述**： List available formats    
#### `/schematic loadall [<format>] <filename|url>`
**权限**： `worldedit.clipboard.load`, `worldedit.schematic.load`, `worldedit.schematic.upload`    
**描述**： Load multiple clipboards<br />The -r flag will apply random rotation    

---

### **Clipboard Commands** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/ClipboardCommands.java)`|`[`top`](#overview)`]`
> (Related commands to copy and pasting blocks: [More Info](https://goo.gl/z2ScQR))    

---

#### `//copy  [-e] [-m]`
**权限**： `worldedit.clipboard.copy`    
**描述**： Copy the selection to the clipboard<br />Flags:<br />  -e skips copying entities<br />  -m sets a source mask so that excluded blocks become air<br />  -b copies biomes<br />WARNING: Pasting entities cannot yet be undone!    
#### `//flip [<direction>]`
**权限**： `worldedit.clipboard.flip`    
**描述**： Flips the contents of the clipboard across the point from which the copy was made.    
#### `//rotate <y-axis> [<x-axis>] [<z-axis>]`
**权限**： `worldedit.clipboard.rotate`    
**描述**： Non-destructively rotate the contents of the clipboard.<br />Angles are provided in degrees and a positive angle will result in a clockwise rotation. Multiple rotations can be stacked. Interpolation is not performed so angles should be a multiple of 90 degrees.    
#### `//lazycopy  [-e] [-m]`
**权限**： `worldedit.clipboard.lazycopy`    
**描述**： Lazily copy the selection to the clipboard<br />Flags:<br />  -e skips copying entities<br />  -m sets a source mask so that excluded blocks become air<br />  -b copies biomes<br />WARNING: Pasting entities cannot yet be undone!    
#### `//place  [-s] [-a] [-o]`
**权限**： `worldedit.clipboard.place`    
**描述**： Places the clipboard's contents without applying transformations (e.g. rotate).<br />Flags:<br />  -a skips air blocks<br />  -o pastes at the original position<br />  -s selects the region after pasting    
#### `//cut [leave-id] [-e] [-m]`
**权限**： `worldedit.clipboard.cut`    
**描述**： Copy the selection to the clipboard<br />Flags:<br />  -e skips entity copy<br />  -m sets a source mask so that excluded blocks become air<br />  -b copies biomes<br />WARNING: Cutting and pasting entities cannot yet be undone!    
#### `/download `
**权限**： `worldedit.clipboard.download`    
**描述**： Downloads your clipboard through the configured web interface    
#### `/asset [category]`
**权限**： `worldedit.clipboard.asset`    
**描述**： Saves your clipboard to the asset web interface    
#### `//paste  [-s] [-a] [-o]`
**权限**： `worldedit.clipboard.paste`    
**描述**： Pastes the clipboard's contents.<br />Flags:<br />  -a skips air blocks<br />  -b skips pasting biomes<br />  -e skips pasting entities<br />  -o pastes at the original position<br />  -s selects the region after pasting    
#### `//lazycut  [-e] [-m]`
**权限**： `worldedit.clipboard.lazycut`    
**描述**： Lazily cut the selection to the clipboard<br />Flags:<br />  -e skips entity copy<br />  -m sets a source mask so that excluded blocks become air<br />  -b copies biomes<br />WARNING: Pasting entities cannot yet be undone!    
#### `/clearclipboard `
**权限**： `worldedit.clipboard.clear`    
**描述**： Clear your clipboard    

---

### **Generation Commands** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/GenerationCommands.java)`|`[`top`](#overview)`]`
> (Create structures and features: [More Info](https://goo.gl/KuLFRW))    

---

#### `//image <imgur> [randomize=true] [complexity=100]`
**权限**： `worldedit.generation.image`    
**描述**： Generate an image    
#### `//generate <block> <expression> [-h] [-r] [-o] [-c]`
**权限**： `worldedit.generation.shape`    
**描述**： Generates a shape according to a formula that is expected to<br />return positive numbers (true) if the point is inside the shape<br />Optionally set type/data to the desired block.<br />Flags:<br />  -h to generate a hollow shape<br />  -r to use raw minecraft coordinates<br />  -o is like -r, except offset from placement.<br />  -c is like -r, except offset selection center.<br />If neither -r nor -o is given, the selection is mapped to -1..1<br />See also tinyurl.com/wesyntax.    
#### `//cyl <block> <radius>[,<radius>] [height] [-h]`
**权限**： `worldedit.generation.cylinder`    
**描述**： Generates a cylinder.<br />By specifying 2 radii, separated by a comma,<br />you can generate elliptical cylinders.<br />The 1st radius is north/south, the 2nd radius is east/west.    
#### `//sphere <block> <radius>[,<radius>,<radius>] [raised?] [-h]`
**权限**： `worldedit.generation.sphere`    
**描述**： Generates a filled sphere.<br />By specifying 3 radii, separated by commas,<br />you can generate an ellipsoid. The order of the ellipsoid radii<br />is north/south, up/down, east/west.    
#### `//ore <mask> <pattern> <size> <freq> <rarity> <minY> <maxY>`
**权限**： `worldedit.generation.ore`    
**描述**： Generates ores    
#### `//caves [size=8] [freq=40] [rarity=7] [minY=8] [maxY=127] [sysFreq=1] [sysRarity=25] [pocketRarity=0] [pocketMin=0] [pocketMax=3]`
**权限**： `worldedit.generation.caves`    
**描述**： Generates a cave network    
#### `//hcyl <pattern> <radius>[,<radius>] [height]`
**权限**： `worldedit.generation.cylinder`    
**描述**： Generates a hollow cylinder.<br />By specifying 2 radii, separated by a comma,<br />you can generate elliptical cylinders.<br />The 1st radius is north/south, the 2nd radius is east/west.    
#### `//ores `
**权限**： `worldedit.generation.ore`    
**描述**： Generates ores    
#### `//hsphere <block> <radius>[,<radius>,<radius>] [raised?]`
**权限**： `worldedit.generation.sphere`    
**描述**： Generates a hollow sphere.<br />By specifying 3 radii, separated by commas,<br />you can generate an ellipsoid. The order of the ellipsoid radii<br />is north/south, up/down, east/west.    
#### `/forestgen [size] [type] [density]`
**权限**： `worldedit.generation.forest`    
**描述**： Generate a forest    
#### `//hpyramid <block> <size>`
**权限**： `worldedit.generation.pyramid`    
**描述**： Generate a hollow pyramid    
#### `/pumpkins [size]`
**权限**： `worldedit.generation.pumpkins`    
**描述**： Generate pumpkin patches    
#### `//pyramid <block> <size> [-h]`
**权限**： `worldedit.generation.pyramid`    
**描述**： Generate a filled pyramid    
#### `//generatebiome <biome> <expression> [-h] [-r] [-o] [-c]`
**权限**： `worldedit.generation.shape`, `worldedit.biome.set`    
**描述**： Generates a shape according to a formula that is expected to<br />return positive numbers (true) if the point is inside the shape<br />Sets the biome of blocks in that shape.<br />Flags:<br />  -h to generate a hollow shape<br />  -r to use raw minecraft coordinates<br />  -o is like -r, except offset from placement.<br />  -c is like -r, except offset selection center.<br />If neither -r nor -o is given, the selection is mapped to -1..1<br />See also tinyurl.com/wesyntax.    

---

### **Biome Commands** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/BiomeCommands.java)`|`[`top`](#overview)`]`
> (Change, list and inspect biomes)    

---

#### `//setbiome <biome> [-p]`
**权限**： `worldedit.biome.set`    
**描述**： Set the biome of the region.<br />By default use all the blocks contained in your selection.<br />-p use the block you are currently in    
#### `/biomeinfo  [-p] [-t]`
**权限**： `worldedit.biome.info`    
**描述**： Get the biome of the block.<br />By default use all the blocks contained in your selection.<br />-t use the block you are looking at.<br />-p use the block you are currently in    
#### `/biomelist [page]`
**权限**： `worldedit.biome.list`    
**描述**： Gets all biomes available.    

---

### **Anvil Commands** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/boydti/fawe/command/AnvilCommands.java)`|`[`top`](#overview)`]`
> (Manipulate billions of blocks: [More Info](https://github.com/c7w/FastAsyncWorldedit/wiki/Anvil-API))    

---

#### `/anvil count <ids> [-d]`
**权限**： `worldedit.anvil.count`    
**描述**： Count blocks in a selection    
#### `/anvil replace [from-block] <to-block>`
**权限**： `worldedit.anvil.replace`    
**描述**： Replace all blocks in the selection with another    
#### `/anvil replaceall <folder> [from-block] <to-block> [-d] [-f]`
**权限**： `worldedit.anvil.replaceall`    
**描述**： Replace all blocks in the selection with another<br />The -d flag disabled wildcard data matching    
#### `/anvil copy `
**权限**： `worldedit.anvil.copychunks`    
**描述**： Lazily copy chunks to your anvil clipboard    
#### `/anvil paste  [-c]`
**权限**： `worldedit.anvil.pastechunks`    
**描述**： Paste the chunks from your anvil clipboard.<br />The -c flag will align the paste to the chunks.    
#### `/anvil distr `
**权限**： `worldedit.anvil.distr`    
**描述**： Replace all blocks in the selection with another    
#### `/anvil trimallplots `
**权限**： `worldedit.anvil.trimallplots`    
**描述**： Trim chunks in a Plot World<br />Unclaimed chunks will be deleted<br />Unmodified chunks will be deleted<br />Use -v to also delete unvisited chunks    
#### `/anvil countall <folder> [hasSky] <id> [-d]`
**权限**： `worldedit.anvil.countall`    
**描述**： Count all blocks in a world    
#### `/anvil clear `
**权限**： `worldedit.anvil.clear`    
**描述**： Clear the chunks in a selection (delete without defrag)    
#### `/anvil removelayers <id>`
**权限**： `worldedit.anvil.removelayer`    
**描述**： Remove if all the selected layers in a chunk match the provided id    
#### `/anvil replacepattern [from-mask] <to-pattern>`
**权限**： `worldedit.anvil.replace`    
**描述**： Replace all blocks in the selection with a pattern    
#### `/anvil remapall <folder>`
**权限**： `worldedit.anvil.remapall`    
**描述**： Remap the world between MCPE/PC values    
#### `/anvil deletealloldregions <folder> <time>`
**权限**： `worldedit.anvil.deletealloldregions`    
**描述**： Delete regions which haven't been accessed in a certain amount of time<br />You can use seconds (s), minutes (m), hours (h), days (d), weeks (w), years (y)<br />(months are not a unit of time)<br />E.g. 8h5m12s    
#### `/anvil replaceallpattern <folder> [from-block] <to-pattern> [-d] [-m]`
**权限**： `worldedit.anvil.replaceall`    
**描述**： Replace all blocks in the selection with another    
#### `/anvil deleteallunvisited <folder> <age-ticks> [file-age=60000]`
**权限**： `worldedit.anvil.deleteallunvisited`    
**描述**： Delete all chunks which haven't been occupied for `age-ticks` (20t = 1s) and <br />Have not been accessed since `file-duration` (ms) after creation and<br />Have not been used in the past `chunk-inactivity` (ms)The auto-save interval is the recommended value for `file-duration` and `chunk-inactivity`    

---

### **Super Pickaxe Commands** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/SuperPickaxeCommands.java)`|`[`top`](#overview)`]`
> (Super-pickaxe commands: [More Info](https://goo.gl/aBtGHo))    

---

#### `/sp recur <radius>`
**权限**： `worldedit.superpickaxe.recursive`    
**描述**： Enable the recursive super pickaxe pickaxe mode    
#### `/sp area <radius>`
**权限**： `worldedit.superpickaxe.area`    
**描述**： Enable the area super pickaxe pickaxe mode    
#### `/sp single `
**权限**： `worldedit.superpickaxe`    
**描述**： Enable the single block super pickaxe mode    

---

### **Navigation Commands** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/NavigationCommands.java)`|`[`top`](#overview)`]`
> (Commands for moving the player around: [More Info](https://goo.gl/uQTUiT))    

---

#### `/descend [# of floors]`
**权限**： `worldedit.navigation.descend`    
**描述**： Go down a floor    
#### `/ascend [# of levels]`
**权限**： `worldedit.navigation.ascend`    
**描述**： Go up a floor    
#### `/thru `
**权限**： `worldedit.navigation.thru.command`    
**描述**： Passthrough walls    
#### `/jumpto [world,x,y,z]`
**权限**： `worldedit.navigation.jumpto.command`    
**描述**： Teleport to a location    
#### `/ceil [clearance] [-f] [-g]`
**权限**： `worldedit.navigation.ceiling`    
**描述**： Go to the celing    
#### `/up <block> [-f] [-g]`
**权限**： `worldedit.navigation.up`    
**描述**： Go upwards some distance    
#### `/unstuck `
**权限**： `worldedit.navigation.unstuck`    
**描述**： Escape from being stuck inside a block    

---

### **Snapshot Commands** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/SnapshotCommands.java)`|`[`top`](#overview)`]`
> (List, load and view information related to snapshots)    

---

#### `/snapshotlist [num]`
**权限**： `worldedit.snapshots.list`    
**描述**： List snapshots    
#### `/snapshotafter <date>`
**权限**： `worldedit.snapshots.restore`    
**描述**： Choose the nearest snapshot after a date    
#### `/snapshotbefore <date>`
**权限**： `worldedit.snapshots.restore`    
**描述**： Choose the nearest snapshot before a date    
#### `/snapshotuse <snapshot>`
**权限**： `worldedit.snapshots.restore`    
**描述**： Choose a snapshot to use    
#### `/snapshotsel <index>`
**权限**： `worldedit.snapshots.restore`    
**描述**： Choose the snapshot based on the list id    

---

### **Snapshot Util Commands** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/SnapshotUtilCommands.java)`|`[`top`](#overview)`]`
> ([More Info](http://wiki.sk89q.com/wiki/WorldEdit/Snapshots))    

---

#### `/restore [snapshot]`
**权限**： `worldedit.snapshots.restore`    
**描述**： Restore the selection from a snapshot    

---

### **Scripting Commands** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/ScriptingCommands.java)`|`[`top`](#overview)`]`
> (Run craftscripts: [More Info](https://goo.gl/dHDxLG))    

---

#### `/cs <filename> [args...]`
**权限**： `worldedit.scripting.execute`    
**描述**： Execute a CraftScript    
#### `/.s [args...]`
**权限**： `worldedit.scripting.execute`    
**描述**： Execute last CraftScript    

---

### **Chunk Commands** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/ChunkCommands.java)`|`[`top`](#overview)`]`
> ([legacy] Inspect chunks: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Chunk_tools))    

---

#### `/chunkinfo `
**权限**： `worldedit.chunkinfo`    
**描述**： Get information about the chunk that you are inside    
#### `/listchunks `
**权限**： `worldedit.listchunks`    
**描述**： List chunks that your selection includes    
#### `/delchunks `
**权限**： `worldedit.delchunks`    
**描述**： Deprecated, use anvil commands    

---

### **Options Commands** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/OptionsCommands.java)`|`[`top`](#overview)`]`
> (Player toggles, settings and item info)    

---

#### `//searchitem <query> [-b] [-i]`
**描述**： Searches for an item.<br />Flags:<br />  -b only search for blocks<br />  -i only search for items    
#### `//gtransform [transform]`
**权限**： `worldedit.global-trasnform`    
**描述**： Set the global transform    
#### `//toggleplace `
**描述**： Switch between your position and pos1 for placement    
#### `//tips `
**描述**： Toggle FAWE tips    
#### `//gsmask [mask]`
**权限**： `worldedit.global-mask`    
**描述**： The global source mask applies to all edits you do and masks based on the source blocks (e.g. the blocks in your clipboard)    
#### `//gmask [mask]`
**权限**： `worldedit.global-mask`    
**描述**： The global destination mask applies to all edits you do and masks based on the destination blocks (i.e. the blocks in the world).    
#### `//fast [on|off]`
**权限**： `worldedit.fast`    
**描述**： Toggles FAWE undo    

---

### **Brush Options Commands** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/BrushOptionsCommands.java)`|`[`top`](#overview)`]`
> (Tool commands)    

---

#### `/target [mode]`
**描述**： Toggle between different target modes    
#### `/size [pattern]`
**权限**： `worldedit.brush.options.size`    
**描述**： Set the brush size    
#### `//listbrush [mine|<filter>] [page=1] [-d] [-n] [-p]`
**权限**： `worldedit.brush.list`    
**描述**： List all brushes in the brush directory<br /> -p <page> prints the requested page    
#### `/mask [mask]`
**权限**： `worldedit.brush.options.mask`    
**描述**： Set the brush destination mask    
#### `/range [pattern]`
**权限**： `worldedit.brush.options.range`    
**描述**： Set the brush range    
#### `/transform [transform]`
**权限**： `worldedit.brush.options.transform`    
**描述**： Set the brush transform    
#### `/mat [pattern]`
**权限**： `worldedit.brush.options.material`    
**描述**： Set the brush material    
#### `/patterns [page=1|search|pattern]`
**描述**： Patterns determine what blocks are placed<br /> - Use [brackets] for arguments<br /> - Use , to OR multiple<br />e.g. #surfacespread[10][#existing],andesite<br />More Info: https://git.io/vSPmA    
#### `/savebrush [name]`
**权限**： `worldedit.brush.save`    
**描述**： Save your current brush<br />use the -g flag to save globally    
#### `/loadbrush [name]`
**权限**： `worldedit.brush.load`    
**描述**： load a brush    
#### `/transforms [page=1|search|transform]`
**描述**： Transforms modify how a block is placed<br /> - Use [brackets] for arguments<br /> - Use , to OR multiple<br /> - Use & to AND multiple<br />More Info: https://git.io/v9KHO    
#### `/primary [brush arguments]`
**描述**： Set the right click brush    
#### `// [on|off]`
**权限**： `worldedit.superpickaxe`    
**描述**： Toggle the super pickaxe function    
#### `/targetmask [mask]`
**描述**： Set the targeting mask    
#### `/none `
**描述**： Unbind a bound tool from your current item    
#### `/visualize [mode=0]`
**描述**： Toggle between different visualization modes<br />0 = No visualization<br />1 = Single block at target position<br />2 = Glass showing what blocks will be changed    
#### `/scroll [none|clipboard|mask|pattern|range|size|visual|target]`
**描述**： Toggle between different target modes    
#### `/secondary [brush arguments]`
**描述**： Set the left click brush    
#### `/smask [mask]`
**权限**： `worldedit.brush.options.mask`    
**描述**： Set the brush source mask    
#### `/masks [page=1|search|mask]`
**描述**： Masks determine if a block can be placed<br /> - Use [brackets] for arguments<br /> - Use , to OR multiple<br /> - Use & to AND multiple<br />e.g. >[stone,dirt],#light[0][5],$jungle<br />More Info: https://git.io/v9r4K    

---

### **Tool Commands** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/ToolCommands.java)`|`[`top`](#overview)`]`
> (Bind functions to held items: [More Info](https://goo.gl/xPnPxj))    

---

#### `/tool tree [type]`
**权限**： `worldedit.tool.tree`    
**描述**： Tree generator tool    
#### `/tool repl <block>`
**权限**： `worldedit.tool.replacer`    
**描述**： Block replacer tool    
#### `/tool info `
**权限**： `worldedit.tool.info`    
**描述**： Block information tool    
#### `/tool lrbuild <leftclick block> <rightclick block>`
**权限**： `worldedit.tool.lrbuild`    
**描述**： Long-range building tool    
#### `/tool cycler `
**权限**： `worldedit.tool.data-cycler`    
**描述**： Block data cycler tool    
#### `/tool deltree `
**权限**： `worldedit.tool.deltree`    
**描述**： Floating tree remover tool    
#### `/tool inspect `
**权限**： `worldedit.tool.inspect`    
**描述**： Chooses the inspect brush    
#### `/tool floodfill <pattern> <range>`
**权限**： `worldedit.tool.flood-fill`    
**描述**： Flood fill tool    
#### `/tool farwand `
**权限**： `worldedit.tool.farwand`    
**描述**： Wand at a distance tool    

---

### **Brush Commands** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/BrushCommands.java)`|`[`top`](#overview)`]`
> (Commands to build and draw from far away. [More Info](https://git.io/vSPYf))    

---

#### `/brush copypaste [depth=5]`
**权限**： `worldedit.brush.copy`    
**描述**： Left click the base of an object to copy.<br />Right click to paste<br />The -r flag Will apply random rotation on paste<br />Note: Works well with the clipboard scroll action<br />Video: https://www.youtube.com/watch?v=RPZIaTbqoZw    
#### `/brush command <radius> [cmd1;cmd2...]`
**权限**： `worldedit.brush.command`    
**描述**： Run the commands at the clicked position.<br /> - Your selection will be expanded to the specified size around each point<br /> - Placeholders: {x}, {y}, {z}, {world}, {size}    
#### `/brush populateschematic <mask> <file|folder|url> [radius=30] [points=5] [-r]`
**权限**： `worldedit.brush.populateschematic`    
**描述**： Chooses the scatter schematic brush.<br />The -r flag will apply random rotation    
#### `/brush scmd <scatter-radius> <points> <cmd-radius=1> <cmd1;cmd2...>`
**权限**： `worldedit.brush.scattercommand`    
**描述**： Run commands at random points on a surface<br /> - The scatter radius is the min distance between each point<br /> - Your selection will be expanded to the specified size around each point<br /> - Placeholders: {x}, {y}, {z}, {world}, {size}    
#### `/brush erode [radius=5]`
**权限**： `worldedit.brush.erode`    
**描述**： Erodes terrain    
#### `/brush pull [radius=5]`
**权限**： `worldedit.brush.pull`    
**描述**： Pull terrain towards you    
#### `/brush blendball [radius=5]`
**权限**： `worldedit.brush.blendball`    
**描述**： Smooths and blends terrain<br />Pic: https://i.imgur.com/cNUQUkj.png -> https://i.imgur.com/hFOFsNf.png    
#### `/brush stencil <pattern> [radius=5] [file|#clipboard|imgur=null] [rotation=360] [yscale=1.0]`
**权限**： `worldedit.brush.stencil`    
**描述**： Use a height map to paint any surface.<br />The -w flag will only apply at maximum saturation<br />The -r flag will apply random rotation    
#### `/brush splatter <pattern> [radius=5] [seeds=1] [recursion=5] [solid=true]`
**权限**： `worldedit.brush.splatter`    
**描述**： Sets a bunch of blocks randomly on a surface.<br />Pic: https://i.imgur.com/hMD29oO.png<br />Example: /br splatter stone,dirt 30 15<br />Note: The seeds define how many splotches there are, recursion defines how large, solid defines whether the pattern is applied per seed, else per block.    
#### `/brush cylinder <block> [radius=2] [height=1] [-h]`
**权限**： `worldedit.brush.cylinder`    
**描述**： Creates a cylinder.<br />The -h flag creates hollow cylinders instead.    
#### `/brush shatter <pattern> [radius=10] [count=10]`
**权限**： `worldedit.brush.shatter`    
**描述**： Creates uneven lines separating terrain into multiple pieces<br />Pic: https://i.imgur.com/2xKsZf2.png    
#### `/brush circle <pattern> [radius=5]`
**权限**： `worldedit.brush.sphere`    
**描述**： Creates a circle which revolves around your facing direction.<br />Note: Decrease brush radius, and enabled visualization to assist with placement mid-air    
#### `/brush smooth [size=2] [iterations=4] [-n]`
**权限**： `worldedit.brush.smooth`    
**描述**： Chooses the terrain softener brush.<br />The -n flag makes it only consider naturally occurring blocks.    
#### `/brush ex [radius=5]`
**权限**： `worldedit.brush.ex`    
**描述**： Shortcut fire extinguisher brush    
#### `/brush gravity [radius=5] [-h]`
**权限**： `worldedit.brush.gravity`    
**描述**： This brush simulates the affect of gravity.<br />The -h flag makes it affect blocks starting at the world's max y, instead of the clicked block's y + radius.    
#### `/brush sspl <pattern> [size=0] [tension=0] [bias=0] [continuity=0] [quality=10]`
**权限**： `worldedit.brush.surfacespline`    
**描述**： Create a spline on the surface<br />Video: https://www.youtube.com/watch?v=zSN-2jJxXlM    
#### `/brush spline <pattern>`
**权限**： `worldedit.brush.spline`    
**描述**： Click to select some objects,click the same block twice to connect the objects.<br />Insufficient brush radius, or clicking the the wrong spot will result in undesired shapes. The shapes must be simple lines or loops.<br />Pic1: http://i.imgur.com/CeRYAoV.jpg -> http://i.imgur.com/jtM0jA4.png<br />Pic2: http://i.imgur.com/bUeyc72.png -> http://i.imgur.com/tg6MkcF.png    
#### `/brush surface <pattern> [radius=5]`
**权限**： `worldedit.brush.surface`    
**描述**： Use a height map to paint any surface.<br />The -w flag will only apply at maximum saturation<br />The -r flag will apply random rotation    
#### `/brush layer <radius> [color|<pattern1> <patern2>...]`
**权限**： `worldedit.brush.layer`    
**描述**： Replaces terrain with a layer.<br />Example: /br layer 5 95:1 95:2 35:15 - Places several layers on a surface<br />Pic: https://i.imgur.com/XV0vYoX.png    
#### `/brush sphere <pattern> [radius=2] [-h]`
**权限**： `worldedit.brush.sphere`    
**描述**： Creates a sphere.<br />The -h flag creates hollow spheres instead.    
#### `/brush clipboard `
**权限**： `worldedit.brush.clipboard`    
**描述**： Chooses the clipboard brush.<br />The -a flag makes it not paste air.<br />Without the -p flag, the paste will appear centered at the target location. With the flag, then the paste will appear relative to where you had stood relative to the copied area when you copied it.    
#### `/brush recursive <pattern-to> [radius=5]`
**权限**： `worldedit.brush.recursive`    
**描述**： Set all connected blocks<br />The -d flag Will apply in depth first order<br />Note: Set a mask to recurse along specific blocks    
#### `/brush scatter <pattern> [radius=5] [points=5] [distance=1] [-o]`
**权限**： `worldedit.brush.scatter`    
**描述**： Set a number of blocks randomly on a surface each a certain distance apart.<br /> The -o flag will overlay the block<br />Video: https://youtu.be/RPZIaTbqoZw?t=34s    
#### `/brush line <pattern> [radius=0] [-h] [-s] [-f]`
**权限**： `worldedit.brush.line`    
**描述**： Create lines.<br />The -h flag creates only a shell<br />The -s flag selects the clicked point after drawing<br />The -f flag creates a flat line    
#### `/brush height [radius=5] [file|#clipboard|imgur=null] [rotation=0] [yscale=1.00] [-h]`
**权限**： `worldedit.brush.height`    
**描述**： This brush raises and lowers land.<br /> - The `-r` flag enables random off-axis rotation<br /> - The `-l` flag will work on snow layers<br /> - The `-s` flag disables smoothing<br />Note: Note: Use a negative yscale to reduce height<br />Snow Pic: https://i.imgur.com/Hrzn0I4.png    
#### `/brush butcher [radius=5] [-p] [-l] [-a] [-n] [-g] [-b] [-t] [-f] [-r]`
**权限**： `worldedit.brush.butcher`    
**描述**： Kills nearby mobs within the specified radius.<br />Flags:<br />  -p also kills pets.<br />  -n also kills NPCs.<br />  -g also kills Golems.<br />  -a also kills animals.<br />  -b also kills ambient mobs.<br />  -t also kills mobs with name tags.<br />  -f compounds all previous flags.<br />  -r also destroys armor stands.<br />  -l currently does nothing.    
#### `/brush flatten [radius=5] [file|#clipboard|imgur=null] [rotation=0] [yscale=1.00] [-h]`
**权限**： `worldedit.brush.height`    
**描述**： Flatten brush flattens terrain<br /> - The `-r` flag enables random off-axis rotation<br /> - The `-l` flag will work on snow layers<br /> - The `-s` flag disables smoothing    
#### `/brush cliff [radius=5] [file|#clipboard|imgur=null] [rotation=0] [yscale=1.00] [-h]`
**权限**： `worldedit.brush.height`    
**描述**： This brush flattens terrain and creates cliffs.<br /> - The `-r` flag enables random off-axis rotation<br /> - The `-l` flag will work on snow layers<br /> - The `-s` flag disables smoothing    

---

### **/Masks** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/MaskCommands.java)`|`[`top`](#overview)`]`
> (Help for the various masks. [More Info](https://git.io/v9r4K))    
Masks determine if a block can be placed
 - Use [brackets] for arguments
 - Use , to OR multiple
 - Use & to AND multiple
e.g. >[stone,dirt],#light[0][5],$jungle
More Info: https://git.io/v9r4K    

---

#### `#offset <dx> <dy> <dz> <mask>`
**描述**： Offset a mask    
#### `% <chance>`
**描述**： percentage chance    
#### `#id `
**描述**： Restrict to initial id    
#### `#data `
**描述**： Restrict to initial data    
#### `{ <min> <max>`
**描述**： Restricts blocks to within a specific radius range of the initial block    
#### `#existing `
**描述**： If there is a non air block    
#### `$ <biome>`
**描述**： in a specific biome. For a list of biomes use //biomelist    
#### `#surface `
**描述**： Restrict to surfaces (any solid block touching air)    
#### `! <mask>`
**描述**： Negate another mask    
#### `= <expression>`
**描述**： expression mask    
#### `#region `
**描述**： inside the provided selection    
#### `\ <min> <max>`
**描述**： Restrict to specific terrain angle<br />The -o flag will only overlayExample: /[0d][45d]<br />Explanation: Allows any block where the adjacent block is between 0 and 45 degrees.<br />Example: /[3][20]<br />Explanation: Allows any block where the adjacent block is between 3 and 20 blocks below    
#### `#dregion `
**描述**： inside the player's selection    
#### `#xaxis `
**描述**： Restrict to initial x axis    
#### `#yaxis `
**描述**： Restrict to initial y axis    
#### `#opacity <min> <max>`
**描述**： Restrict to specific opacity levels    
#### `#light <min> <max>`
**描述**： Restrict to specific light levels    
#### `#blocklight <min> <max>`
**描述**： Restrict to specific block light levels    
#### `#haslight `
**描述**： Restricts to blocks with light (sky or emitted)    
#### `~ <mask> [min=1] [max=8]`
**描述**： Adjacent to a specific number of other blocks    
#### `#brightness <min> <max>`
**描述**： Restrict to specific block brightness    
#### `#nolight `
**描述**： Restrict to blocks without light (sky or emitted)    
#### `#skylight <min> <max>`
**描述**： Restrict to specific sky light levels    
#### `#simplex <scale=10> <min=0> <max=100>`
**描述**： Use simplex noise as the mask    
#### `#zaxis `
**描述**： Restrict to initial z axis    
#### `> <mask>`
**描述**： above a specific block    
#### `#wall `
**描述**： Restrict to walls (any block n,e,s,w of air)    
#### `| <mask> <min> <max>`
**描述**： sides with a specific number of other blocks    
#### `#iddata `
**描述**： Restrict to initial block id and data    
#### `< <mask>`
**描述**： below a specific block    
#### `#solid `
**描述**： If there is a solid block    

---

### **/Patterns** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/PatternCommands.java)`|`[`top`](#overview)`]`
> (Help for the various patterns. [More Info](https://git.io/vSPmA))    
Patterns determine what blocks are placed
 - Use [brackets] for arguments
 - Use , to OR multiple
e.g. #surfacespread[10][#existing],andesite
More Info: https://git.io/vSPmA    

---

#### `#offset <dx> <dy> <dz> <pattern>`
**描述**： Offset a pattern    
#### `#mask <mask> <pattern-true> <pattern-false>`
**描述**： Apply a pattern depending on a mask    
#### `#id <pattern>`
**描述**： Only change the block id    
#### `#spread <dx> <dy> <dz> <pattern>`
**描述**： Randomly spread blocks    
#### `#buffer <pattern>`
**描述**： Only place a block once while a pattern is in use<br />Use with a brush when you don't want to apply to the same spot twice    
#### `#clipboard `
**描述**： Use the blocks in your clipboard as the pattern    
#### `#relative <pattern>`
**描述**： Offset the pattern to where you click    
#### `#data <pattern>`
**描述**： Only change the block data    
#### `#biome <biome>`
**描述**： Set the biome    
#### `#existing `
**描述**： Use the block that is already there    
#### `= <expression>`
**描述**： Expression pattern: http://wiki.sk89q.com/wiki/WorldEdit/Expression_syntax    
#### `#simplex <scale=10> <pattern>`
**描述**： Use simplex noise to randomize blocks    
#### `#averagecolor <color> [randomize=true] [max-complexity=100]`
**描述**： Average between the existing block and a color    
#### `#desaturate [percent=100] [randomize=true] [max-complexity=100]`
**描述**： Desaturated color of the existing block    
#### `#darken [randomize=true] [max-complexity=100]`
**描述**： Darken the existing block    
#### `#fullcopy [schem|folder|url=#copy] [rotate=false] [flip=false]`
**描述**： Places your full clipboard at each block    
#### `#buffer2d <pattern>`
**描述**： Only place a block once in a column while a pattern is in use    
#### `#lighten [randomize=true] [max-complexity=100]`
**描述**： Lighten the existing block    
#### `#saturate <color> [randomize=true] [max-complexity=100]`
**描述**： Saturate the existing block with a color    
#### `#anglecolor [randomize=true] [max-complexity=100]`
**描述**： A darker block based on the existing terrain angle    
#### `#iddatamask <bitmask=15> <pattern>`
**描述**： Use the pattern's id and the existing blocks data with the provided mask<br /> - Use to replace slabs or where the data values needs to be shifted instead of set    
#### `#angledata `
**描述**： Block data based on the existing terrain angle    
#### `#!x <pattern>`
**描述**： The pattern will not be provided the z axis info.<br />Example: #!x[#!z[#~[#l3d[pattern]]]]    
#### `#!y <pattern>`
**描述**： The pattern will not be provided the y axis info    
#### `#linear <pattern>`
**描述**： Sequentially set blocks from a list of patterns    
#### `#!z <pattern>`
**描述**： The pattern will not be provided the z axis info    
#### `#surfacespread <distance> <pattern>`
**描述**： Randomly change the position to another block on the surface    
#### `#linear3d <pattern>`
**描述**： Use the x,y,z coordinate to pick a block from the list    
#### `#solidspread <dx> <dy> <dz> <pattern>`
**描述**： Randomly spread solid blocks    
#### `#color <color>`
**描述**： Use the block closest to a specific color    

---

### **/Transforms** `[`[`edit`](https://github.com/c7w/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/TransformCommands.java)`|`[`top`](#overview)`]`
> (Help for the various transforms. [More Info](https://git.io/v9KHO))    
Transforms modify how a block is placed
 - Use [brackets] for arguments
 - Use , to OR multiple
 - Use & to AND multiple
More Info: https://git.io/v9KHO    

---

#### `#offset <dx> <dy> <dz> [transform]`
**描述**： Offset transform    
#### `#rotate <rotateX> <rotateY> <rotateZ> [transform]`
**描述**： All changes will be rotate around the initial position    
#### `#scale <dx> <dy> <dz> [transform]`
**描述**： All changes will be scaled    
#### `#pattern <pattern> [transform]`
**描述**： Always use a specific pattern    
#### `#spread <dx> <dy> <dz> [transform]`
**描述**： Random offset transform    
#### `#linear <transform>`
**描述**： Sequentially pick from a list of transform    
#### `#linear3d <transform>`
**描述**： Use the x,y,z coordinate to pick a transform from the list    

---


### 总览
FAWE 拥有能够让你在远处建筑或涂画的笔刷工具。当你启用了一个笔刷之后，笔刷就会绑定在你当前持有的物品上，你可以将不同的工具绑定在不同类型的物品上，单个物品最多绑定两个笔刷。

### 装备上你的笔刷：
绑定到任意点击上：
`/br <brush>`        
绑定到右键点击上：
`/br primary <brush>`    
绑定到左键点击上：
`/br secondary <brush>`    

### 修改笔刷设置
 - [`/mat <pattern>`](https://github.com/boy0001/FastAsyncWorldedit/wiki/WorldEdit-and-FAWE-patterns) - 修改放置方块的模型
 - [`/mask <mask>`](https://github.com/boy0001/FastAsyncWorldedit/wiki/WorldEdit---FAWE-mask-list) - 修改应该改变的方块的蒙版类型
 - [`/smask <mask>`](https://github.com/boy0001/FastAsyncWorldedit/wiki/WorldEdit---FAWE-mask-list) - 如果方块可以放置的话源模板的改变
 - [`/targetmask <mask>`](https://github.com/boy0001/FastAsyncWorldedit/wiki/WorldEdit---FAWE-mask-list) - 能够被笔刷作为目标的方块，默认值是 `!air`     
 - [`/transform <transform>`](https://github.com/boy0001/FastAsyncWorldedit/wiki/Transforms) - A transform changes where the blocks are placed   
 - `/range <range>` - The distance you can use the brush at   
 - `/size <size>` - The size of the brush (e.g. radius 10 sphere)     
 - `/none` - Unbind tool    
Use the `-h` flag to change the settings for your offhand brush. 

### Change brush targeting
You can change the target mode to assist building in different areas (air, walls, ground etc.)
Changing the `//brush range` can also be useful.    
`/br target <0-3>`      
 - 0 = Target block
 - 1 = Target point directly ahead, distance depends on pitch
 - 2 = Target point, distance depends on height from ground
 - 3 = Target block face

### Add brush actions
Use the mouse wheel to change brush behavior
 - `/br scroll clipboard <file|folder|asset url>`      
 - `/br scroll mask <mask1> <mask2...>`      
 - `/br scroll pattern <mat1> <mat2...>`      
 - `/br scroll range`      
 - `/br scroll size`      
 - `/br scroll target`      

### Resetting a brush
Crouch (`shift`) and click to reset a brush.   
This will for example, clear the clipboard of the copypaste brush, and reset the points in the spline brush.

### Visualize the brush
With FAWE you can visualize how the brush will change blocks:
`/br vis <0-2>`    
 - 0 = No visualization
 - 1 = Single point
 - 2 = All block changes are visualized     

Video: https://www.youtube.com/watch?v=xX-MTSLoNXw    
Pic: https://i.imgur.com/J2g6Qfn.jpg    

### Brushes:
[For a list of brushes, visit the command page.](https://github.com/boy0001/FastAsyncWorldedit/wiki/Commands#brush-commands-)
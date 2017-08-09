# 需要帮助？
如果你在写代码这方面需要帮助的话，请随意在 [IRC](http://webchat.esper.net/?nick=&channels=IntellectualCrafters&fg_color=000&fg_sec_color=000&bg_color=FFF) 这里询问。

# 移植 WorldEdit API 的代码到 FAWE 中
首先，FAWE 不会修改 WorldEdit API 的表现，不过安装 FAWE 之后已经存在的代码会运行的更快。

使代码（使用 WorldEdit API的相关代码）异步工作和将它放入异步线程中一样简单（例如：使用Bukkit 的 scheduler）。

即便如此，FAWE API 也提供了目前 WorldEdit 所不能做到的一些额外功能。下面是一些 WorldEdit 和 FAWE 的例子：

# Maven
储存库（Repository）： `http://ci.athion.net/job/FastAsyncWorldEdit/ws/mvn/`  
前置（Dependency）： `com.boydti:fawe-api:<version>` 或 `com.boydti:fawe-api:latest`    
# Gradle
你能够使用Gradle来为FAWE编码，它已经在本储存库中了：
```
$ gradlew setupDecompWorkspace
$ gradlew build
```
### Threading
 - [Performance tips with FAWE](https://github.com/boy0001/FastAsyncWorldedit/wiki/Some-tips-when-using-the-FAWE-API)
 - [Run sync/async tasks with the FAWE TaskManager](https://github.com/boy0001/FastAsyncWorldedit/wiki/Fawe-TaskManager#sync-task)
 - [Break up complex tasks using FAWE TaskBuilder](https://github.com/boy0001/FastAsyncWorldedit/wiki/TaskBuilder)

### Players
 - [FawePlayer](https://github.com/boy0001/FastAsyncWorldedit/wiki/FawePlayer)
 - [WorldEdit player](https://github.com/boy0001/FastAsyncWorldedit/wiki/WorldEdit-World-Player)
 - [Player Job API](https://github.com/boy0001/FastAsyncWorldedit/wiki/Jobs-API)
 - [Player Progress API](https://github.com/boy0001/FastAsyncWorldedit/wiki/Progress-API)
 - [Player region restrictions](https://github.com/boy0001/FastAsyncWorldedit/wiki/Region-restriction-API)

### Modify the world Async (or load it)
 - [Anvil API](https://github.com/boy0001/FastAsyncWorldedit/wiki/Anvil-API)
 - [WorldEdit world](https://github.com/boy0001/FastAsyncWorldedit/wiki/WorldEdit-World-Player)
 - [EditSession](https://github.com/boy0001/FastAsyncWorldedit/wiki/WorldEdit-EditSession)
 - [Bukkit API wrappers](https://github.com/boy0001/FastAsyncWorldedit/wiki/AsyncWorld)
 - [FaweQueue](https://github.com/boy0001/FastAsyncWorldedit/wiki/FaweQueue)

### NBT and Formats
 - [Schematic pasting](https://github.com/boy0001/FastAsyncWorldedit/wiki/Pasting-a-schematic)
 - [NBT stream API](https://github.com/boy0001/FastAsyncWorldedit/wiki/NBT-stream-API)
 - [Custom clipboard formats](https://github.com/boy0001/FastAsyncWorldedit/wiki/Clipboard-API)
 - [Recovering corrupt NBT](https://github.com/boy0001/FastAsyncWorldedit/wiki/Recovering-corrupt-NBT-files-(MCA-Schematic-etc.))

### NMS abstraction
 - [Light API](https://github.com/boy0001/FastAsyncWorldedit/wiki/Light-API)
 - [NMSMappedFaweQueue](https://github.com/boy0001/FastAsyncWorldedit/wiki/FaweQueue#nms-methods)    
 - [Packet Sending](https://github.com/boy0001/FastAsyncWorldedit/wiki/Packet-sending)

### Web
 - [Web API](https://github.com/boy0001/FastAsyncWorldedit/wiki/Web-API)

### Misc Utilities
 - [Block and Biome colors](https://github.com/boy0001/FastAsyncWorldedit/wiki/TextureUtil---block-and-biome-coloring)

### Extending features
 - [Adding Custom Masks, Patterns or Transforms](https://github.com/boy0001/FastAsyncWorldedit/wiki/Registering-Custom-Masks,-Patterns-and-Transforms)
 - [Adding Custom Brushes or Commands](https://github.com/boy0001/FastAsyncWorldedit/wiki/Registering-custom-brushes-or-commands)
 - [Adding Custom clipboard formats](https://github.com/boy0001/FastAsyncWorldedit/wiki/Clipboard-API)

## FaweAPI class:
https://github.com/boy0001/FastAsyncWorldedit/blob/master/core/src/main/java/com/boydti/fawe/FaweAPI.java

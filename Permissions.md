### 要想获得跟指令相关的权限请： [查看这里](https://github.com/c7w/FastAsyncWorldedit/wiki/Commands)
# 权限：
### 管理员权限：
 - `fawe.admin` （允许通过使用 `/wea` 命令来跳过检测）
 - `fawe.bypass` （自动跳过 WorldEdit 的区域限制）
 - `worldedit.anyblock` （跳过 WorldEdit 插件的 `disallowed-blocks` 的限制）
 - `worldedit.inventory.unrestricted` （当背包限制启用时，跳过该限制）

### 用户权限：
 - `fawe.limit.<限制组名>` （给予玩家给定组的限制）
 - [`fawe.permpack.basic`](https://github.com/c7w/FastAsyncWorldedit/blob/master/bukkit/src/main/resources/plugin.yml#L29) （对于创造服来说可以使用的一堆 WorldEdit 权限）
 - `worldedit.navigation.jumpto.tool` （能够使用 jumpto 魔杖的权限）
 - `worldedit.navigation.thru.tool` （能够使用 thru 魔杖的权限）

### Region permissions:
>FAWE by default is restricted to regions, this is useful for servers wanting to give ordinary players access to WorldEdit.  To enable region restrictions, set config setting `region-restrictions` true, and give players the appropriate region permission.  If you want an admin to be able to WorldEdit anywhere using `//wea` command, give them the `fawe.admin` permission.

 - `fawe.factions`
 - `fawe.plotsquared`
 - `fawe.plotsquared.member` - Allows members (`/plot add`) to WorldEdit
 - `fawe.griefprevention`
 - `fawe.plotme`
 - `fawe.preciousstones`
 - `fawe.residence`
 - `fawe.towny`
 - `fawe.towny.*`
 - `fawe.worldguard`
 - `fawe.worldguard.member`

### Extended WorldEdit permissions:
 - `worldedit.schematic.load.other` (allow loading of schematics in the main schematics folder via ../ when per-player-schematics are enabled)
 - `worldedit.schematic.save.other` (allow asving of schematics in the main schematics folder via ../ when per-player-schematics are enabled)
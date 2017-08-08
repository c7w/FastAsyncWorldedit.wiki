With FAWE you can register your own brushes and commands:
```Java
/**
 * Create a command with the provided aliases and register all methods of the class as sub commands.<br>
 *  - You should try to register commands during startup
 *  - If no aliases are specified, all methods become root commands
 * @param clazz The class containing all the sub command methods
 * @param aliases The aliases to give the command (or none)
 */
FaweAPI.registerCommands(Object clazz, String... aliases);
```
A snippet from the [`BrushCommands`](https://github.com/boy0001/FastAsyncWorldedit/blob/master/core/src/main/java/com/sk89q/worldedit/command/BrushCommands.java) class which registers the cylinder brush
```Java
@Command(
        aliases = { "cylinder", "cyl", "c" },
        usage = "<block> [radius] [height]",
        flags = "h",
        desc = "Choose the cylinder brush",
        help =
                "Chooses the cylinder brush.\n" +
                        "The -h flag creates hollow cylinders instead.",
        min = 1,
        max = 3
)
@CommandPermissions("worldedit.brush.cylinder")
public void cylinderBrush(Player player, LocalSession session, Pattern fill,
                          @Optional("2") double radius, @Optional("1") int height, @Switch('h') boolean hollow) throws WorldEditException {
    worldEdit.checkMaxBrushRadius(radius);
    worldEdit.checkMaxBrushRadius(height);
    BrushTool tool = session.getBrushTool(player);
    tool.setFill(fill);
    tool.setSize(radius);
    if (hollow) {
        tool.setBrush(new HollowCylinderBrush(height), "worldedit.brush.cylinder", player);
    } else {
        tool.setBrush(new CylinderBrush(height), "worldedit.brush.cylinder", player);
    }
    player.print(BBC.getPrefix() + BBC.BRUSH_SPHERE.f(radius, height));
}
```
And the cylinder brush:
```Java
public class CylinderBrush implements Brush {

    private int height;

    public CylinderBrush(int height) {
        this.height = height;
    }

    @Override
    public void build(EditSession editSession, Vector position, Pattern pattern, double size) throws MaxChangedBlocksException {
        if (pattern == null) {
            pattern = new BlockPattern(new BaseBlock(BlockID.COBBLESTONE));
        }
        editSession.makeCylinder(position, Patterns.wrap(pattern), size, size, height, true);
    }

}
```


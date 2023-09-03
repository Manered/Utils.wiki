**Information:**

- **THIS REQUIRES FAST ASYNC WORLD EDIT INSTALLED AS A PLUGIN ON YOUR SERVER!**
- Package `dev.manere.utils.worldedit`
- Class `WorldEditUtils.java`

***

The `WorldEditUtils` class provides utility methods for WorldEdit operations.

**Usage Examples:**

```java
try (Clipboard clipboard = copyClipboard(corner1, corner2, true)) {
    saveSchematic(clipboard, plugin.getDataFolder());
    placeClipboard(loadSchematic(plugin.getDataFolder()), corner1, false);
} catch (Exception e) {
    e.printStackTrace();
}
```

**All Methods:**

Method | Description
:-- | :--
`copyClipboard(Location corner1, Location corner2, boolean shouldCopyEntities)` | Copies a region from the specified corner locations into a clipboard.
`placeClipboard(Clipboard clipboard, Location corner1, boolean ignoreAir)` | Pastes the contents of a clipboard into the world at the specified location.
`saveSchematic(Clipboard clipboard, String path)` | Saves a clipboard to a schematic file.
`loadSchematic(String path)` | Loads a clipboard from a schematic file.

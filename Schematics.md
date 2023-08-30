**Information:**

- Package `dev.manere.utils.fastasyncworldedit`
- Class `SchematicUtils.java`

***

The `SchematicUtils` class provides utility methods for asynchronous WorldEdit schematic operations.

**Usage Examples:**

```java
/**
 * Saves a schematic of the region asynchronously.
 * This saves in the FastAsyncWorldEdit plugin data folder (specifically ~\plugins\FastAsyncWorldEdit\schematics)
 * The location1 and location2 parameters use Bukkit Locations.
 */  
SchematicUtils.saveSchematicAsync(plugin, "myschematic", location1, location2);

/**
 * Pastes a schematic asynchronously at the given location. 
 */
SchematicUtils.pasteSchematicAsync(plugin, "myschematic", location1);
```

**All Methods:**

Method | Description
:-- | :--
`saveSchematicAsync(JavaPlugin plugin, String name, Location corner1, Location corner2)` | Saves a schematic asynchronously.
`saveSchematic(JavaPlugin plugin, String name, Location corner1, Location corner2)` | Saves a schematic.
`getSchematicFile(JavaPlugin plugin, String name)` | Gets the schematic file.
`pasteSchematicAsync(JavaPlugin plugin, String name, Location corner1)` | Pastes a schematic asynchronously.
`pasteSchematic(JavaPlugin plugin, String name, Location corner1)` | Pastes a schematic.

**Information:**

- Package `dev.manere.utils.world`
- Class `WorldUtils.java`

***

The `WorldUtils.java` class manages Bukkit worlds and related operations.

**Usage Examples:**

```java
// Get a world by name
World world = WorldUtils.get(plugin, "world"); 

// Get a world by UUID
UUID worldUUID = UUID.fromString("abcdef01-2345-6789-0123-456789abcdef");
World world = WorldUtils.get(plugin, worldUUID);

// Get name of a world
String name = WorldUtils.getName(world);

// Check if a world exists
if (WorldUtils.worldExists(plugin, "world_nether")) {
  // World exists
}

// Create a new world 
WorldCreator creator = new WorldCreator("world_the_end");
creator.environment(World.Environment.THE_END);
World endWorld = WorldUtils.create(plugin, creator);
```

**All Methods:**
Method | Description
:-- | :--
`get(JavaPlugin plugin, String name)` | Retrieves a Bukkit world by its name.
`get(JavaPlugin plugin, UUID uuid)` | Retrieves a Bukkit world by its UUID.
`getName(World world)` | Retrieves the name of a Bukkit world.
`getName(JavaPlugin plugin, UUID uuid)` | Retrieves the name of a Bukkit world by its UUID.
`worldExists(JavaPlugin plugin, String name)` | Checks whether a Bukkit world with the given name exists.
`create(JavaPlugin plugin, WorldCreator properties)` | Creates a new Bukkit world using the provided WorldCreator properties.
**Information:**

- Package `dev.manere.utils.registration`
- Classes `CommandUtils.java, ListenerUtils.java`

***

The `CommandUtils` and `ListenerUtils` classes are used for for registering commands/listeners.

**Usage Examples:**

```java
CommandUtils.register(plugin, "myCommand", new MyCommand());

ListenerUtils.register(plugin, new JoinListener());
```

**All Methods:**

1. CommandUtils:

Method | Description
:--- | :---
`register(JavaPlugin plugin, String commandName, CommandExecutor executor)` | Registers a command executor for the specified command with the given plugin.

2. ListenerUtils:

Method | Description
:--- | :---
`register(JavaPlugin plugin, Listener listener)` | Registers a Bukkit event listener with the specified plugin.


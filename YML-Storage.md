**Information:**

- Package: `dev.manere.utils.yaml`
- Class: `CustomFileUtils.java`

***

The `CustomFileUtils` class is a utility class for managing custom configuration files using Bukkit's FileConfiguration and YamlConfiguration.

**Usage Examples:**

```java
CustomFileUtils dataConfig = new CustomFileUtils(this, player.getUniqueId() + "_home.yml")
    .setValue("location", player.getLocation())
    .setValue("name", "<#0e73cc>Home 1");

dataConfig.saveConfigAsync();
dataConfig.reloadConfig();

String formattedHomeName = (String) dataConfig.getValue("home_name");
String homeName = ChatColor.stripColor(formattedHomeName);
```

**All Methods:**
Method | Description
:-- | :--
`getConfig()` | Retrieves the underlying FileConfiguration instance.
`saveConfigAsync()` | Asynchronously saves the current state of the configuration to the file.
`saveConfig()` | Synchronously saves the current state of the configuration to the file.
`reloadConfigAsync()` | Asynchronously reloads the configuration from the file.
`reloadConfig()` | Synchronously reloads the configuration from the file.
`setValueAsync(String path, Object value)` | Asynchronously sets a value in the configuration.
`setValue(String path, Object value)` | Synchronously sets a value in the configuration.
`getValue(String path)` | Synchronously retrieves a value from the configuration.
`getConfigAsMap()` | Converts the entire configuration into a map.
`setConfigFromMap(Map<String, Object> dataMap)` | Sets the configuration values from a provided map.
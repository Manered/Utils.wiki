**Information:**

- Package: `dev.manere.utils.yaml`
- Class: `CustomFileUtils.java`

***

The `CustomFileUtils` class is a utility class for managing custom configuration files using Bukkit's FileConfiguration and YamlConfiguration.

**Usage Examples:**

```java
// Initialize the custom config 
dataConfig = new CustomFileUtils(plugin, player.getUniqueId() + "_home.yml"); // For example: 4ad4c78c-d4a4-4d25-91cf-4f001efc46c0_home.yml
        
// Get a config value
String name = dataConfig.getValue("home_name"); 

// Set a config value
dataConfig.setValue("location", player.getLocation());

// Save config
dataConfig.saveConfig();
        
// Reload config
dataConfig.reloadConfig();
        
// Get entire config as map
Map<String, Object> data = dataConfig.getConfigAsMap();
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
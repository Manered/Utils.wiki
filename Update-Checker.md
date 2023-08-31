**Information:**

- Package: `dev.manere.utils.update`
- Class: `UpdateCheckerUtils.java`

***

The `UpdateCheckerUtils` class is utility class for checking and fetching the latest version of a plugin from SpigotMCs API.

**Usage Examples:**
```java
public final class ExamplePlugin extends JavaPlugin {
    public static Utils yamlLib;

    @Override
    public void onEnable() {
        yamlLib = new Utils(this);

        // Check for updates on startup
        if (UpdateCheckerUtils.isOutdated(this, 12345)) {
            getLogger().warning("This server is running an outdated version of MyPlugin. Please update."); 
        }

        // Check for updates every 12 hours 
        UpdateCheckerUtils.checkForUpdatesRegularly(this, 12345, 12, Level.WARNING, "MyPlugin is outdated. New version available!");
    }

}
```

**All Methods:**

Method | Description
:-- | :--
`getLatestVersion(JavaPlugin plugin, int resourceId)` | Fetches the latest version of the plugin from the SpigotMC API.
`isOutdated(JavaPlugin plugin, int resourceId)` | Checks if the current plugin version is outdated.
`checkForUpdatesRegularly(JavaPlugin plugin, int resourceId, int interval, Level outdatedMessageLevel, String outdatedMessage)` | Checks for updates regularly on an interval.
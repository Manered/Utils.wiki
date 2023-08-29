**Information:**
- Package `dev.manere.utils.command`
- Class `CommandBuilder.java`
***
The `CommandBuilder.java` abstract class provides a foundation for creating custom commands.

_PS. I lied when I named the class CommandBuilder. I'm likely gonna change this class soon._

**Usage Examples:**
```java
public class ExamplePlugin extends JavaPlugin, CommandBuilder {

    @Override
    public void onEnable() {
        getCommand("mycommand").setExecutor(new MyCommand());
    }

}
```

```java
public class MyCommand extends CommandBuilder {
    @Override
    public boolean onExecute() {
        if (isPlayer) {
            player.sendMessage("Hello, " + player.getName() + "!");
        } else {
            player.sendMessage("Only players can execute this command!");
        }

        return true;
    }
}

```

**All Methods:**

| Method | Description |
| :--- | :--- |
| `onCommand(@NotNull CommandSender sender, @NotNull Command command, @NotNull String label, String[] args)` | Executes the command when it is triggered. |
| `onExecute()` | This method is called when the command is executed and should be overridden by subclasses to define the behavior of the command. |
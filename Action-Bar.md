**Information:**
- Package `dev.manere.utils.actionbar`
- Class `ActionBarUtils.java`
***
The `ActionBarUtils` class provides methods for sending action bar messages to players. 

**Usage Examples:**
```java
/**
 * Sends an action bar with any text to a player.
 * This only sends for around 2 seconds as that's the default.
 * Now, you can use player.spigot().sendMessage(ChatMessageType position, BaseComponent components) but this is shorter and is the same.
 * This uses ColorUtils.color() by the way, just so you don't have to type it in manually.
 */
ActionBarUtils.send(player, "Hello!");

/**
 * You can also use this to send every single player online a action bar message.
 * This uses ActionBarUtils.sendAsync(plugin, player, text)
 */
ActionBarUtils.sendAll(plugin, "Hello!");

/**
 * You can send a action bar asynchronously as well, because why not.
 * I haven't tested if action bar sending actually has any impact on the server, but if you're sending it to everyone, then maybe.
 */
ActionBarUtils.sendAsync(plugin, player, "Hello!");

/**
 * Lastly, you can send action bars for as long as you want with this.
 * This also uses ActionBarUtils.sendAsync(plugin, player, text), just because why not.
 * delay, period parameters use Minecraft Ticks (1 second = 20 ticks) so both are longs.
 * There's no point to use this method if the period is gonna be set to below 2 seconds. If you want to send it for 10+ seconds, use this.
 */
ActionBarUtils.sendFor(delay, period, plugin, player, "Hello!");

```
**All Methods:**

| Method | Description |
| :--- | :--- |
| ` send(Player player, String text)                                            ` | Sends an action bar text to a specific player. |
| ` sendAll(Plugin plugin, String text)                                         ` | Sends an action bar text to all online players. |
| ` sendFor(long delay, long period, Plugin plugin, Player player, String text) ` | Sends an action bar text periodically to a specific player. |
| ` sendAsync(Plugin plugin, Player player, String text)                        ` | Sends an action bar text to a specific player asynchronously. |
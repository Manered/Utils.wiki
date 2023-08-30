**Information:**

- Package `dev.manere.utils.player`
- Class `PlayerUtils.java`

***

The `PlayerUtils` class is a utility class for common operations related to players in Bukkit.

**Usage Examples:**

```java
/**
 * Resets various attributes and states of the given player to default values.
 *
 * This method does the following:
 *
 * - Makes the player stop flying,
 * - Disables player being allowed to fly via jump key double-tap like in creative mode.
 * - Sets the players game mode to Survival Mode
 * - Sets the players experience level to 0
 * - Sets the players experience points to 0
 * - Sets the players total experience to 0
 * - Sets the players food level to 20
 * - Sets the players health to 20
 * - Clears the players inventory
 */
PlayerUtils.reset(player);

/**
 * Clears the chat for the given player by sending a empty message 250 times.
 */
PlayerUtils.clearChat(player, 250);

/**
 * This just vanishes/unvanishes the player.
 * By the way, when a new player joins or leaves then they'll see you. So you should run this when a player joins.
 */
PlayerUtils.hide(plugin, player);
PlayerUtils.show(plugin, player);

/**
 * Fully heals the given player and restores various attributes.
 * 
 * This method does the following:
 *
 * - Sets the saturation of the player to 20 (max)
 * - Sets the health of the player to the generic max health attribute value.
 * - Sets the arrows in the body of the player to 0
 * - Sets the food level of the player to 20 (max)
 */
PlayerUtils.heal(player);

/**
 * Self explanatory. Sends a message to the player.
 * This method uses ColorUtils.color(text) method for colors.
 */
PlayerUtils.chat(player, text);

... and more
```

**All methods:**

Method | Description
:---   | :---
`reset(Player player)` | Resets various attributes and states of the given player to default values.
`clearChat(Player player, int count)` | Clears the chat for the given player by sending empty messages.
`hide(Plugin plugin, Player player)` | Hides the target player from all other online players.
`show(Plugin plugin, Player player)` | Shows the target player to all other online players.
`heal(Player player)` | Fully heals the given player and restores various attributes.
`chat(Player player, String text)` | Sends a colored message to the given player.
`title(Player player, String title, String subtitle, int fadeIn, int stay, int fadeOut)` | Sends a title and subtitle with customizable timings to the given player.
`broadcastTitle(String title, String subtitle, int fadeIn, int stay, int fadeOut)` | Broadcasts a title and subtitle with customizable timings to all online players.
`teleport(Player player, Location location)` | Teleports the player to the specified location.
`teleport(Player player, Player target)` | Teleports the player to the location of the target player.
`giveItem(Player player, ItemBuilder item)` | Gives the player the specified item.
`clearInventory(Player player)` | Clears the inventory of the specified player.
`applyPotionEffect(Player player, PotionEffectType type, int duration, int amplifier)` | Applies a potion effect to the specified player.
`removePotionEffect(Player player, PotionEffectType type)` | Removes a potion effect from the specified player.
`clearPotionEffects(Player player)` | Clears all active potion effects from the specified player.
`removeItem(Player player, ItemBuilder item)` | Removes the specified item from the player's inventory.
`setGamemodeOfPlayers(GameMode gamemode, List<Player> players)` | Sets the game mode of a list of players.
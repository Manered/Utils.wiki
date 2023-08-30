**Information:**

- Package `dev.manere.utils.listener`
- Class `PlayerDeathByPlayerWithCrystalEvent`

***

The `PlayerDeathByPlayerWithCrystalEvent` class represents an event that occurs when a player is killed by another player using an end crystal.

**Usages Examples:**
```java
public class ExampleEvent extends JavaPlugin implements Listener {

    @Override
    public void onEnable() {
        getServer().getPluginManager().registerEvents(this, this);
    }

    @EventHandler
    public void onCrystalDeath(PlayerDeathByPlayerWithCrystalEvent event) {
        event.getKiller().sendMessage(ColorUtils.color("<gray>[!] Congratulations on killing the player " + event.getVictim() + " with an end crystal!"));
        event.getVictim().sendMessage(ColorUtils.color("<gray>[!] Maybe consider quitting crystal pvp. Don't let the tryhards get you next time!"));
        event.setDeathMessage(ColorUtils.color("<#ff0000>[☠] " + event.getVictim() + " was killed by " + event.getKiller() + " using an end crystal."));
    }

}
```

**All Methods:**
Method | Description
:-- | :--
`getHandlerList()` | Returns the list of event handlers for this event type.
`getHandlers()` | Returns the event handlers for this event type.
`getEventName()` | Convenience method for providing a user-friendly identifier. By default, it is the event's class's simple name.
`setDeathMessage(String deathMessage)` | Sets the death message for the player's death.
`getDeathMessage()` | Gets the death message for the player's death.
`getKiller()` | Gets the player who initiated the kill.
`getVictim()` | Gets the player who was killed.
`getCrystal()` | Gets the entity representing the crystal used in the kill.
`getKeepInventory()` | Checks if the player's inventory should be kept after death.
`setKeepInventory(boolean keepInventory)` | Sets whether the player's inventory should be kept after death.
`getKeepLevel()` | Checks if the player's experience levels should be kept after death.
`setKeepLevel(boolean keepLevel)` | Sets whether the player's experience levels should be kept after death.
`getNewExp()` | Gets the new experience amount for the player after death.
`setNewExp(int exp)` | Sets the new experience amount for the player after death.
`getNewLevel()` | Gets the new level for the player after death.
`setNewLevel(int level)` | Sets the new level for the player after death.
`getNewTotalExp()` | Gets the new total experience amount for the player after death.
`setNewTotalExp(int totalExp)` | Sets the new total experience amount for the player after death.
`getDroppedExp()` | Gets the dropped experience amount upon player's death.
`setDroppedExp(int exp)` | Sets the dropped experience amount upon player's death.
`getDrops()` | Gets the list of items dropped upon player's death.
`getDamage()` | Gets the initial damage dealt to the player by the other entity.
`getFinalDamage()` | Gets the final damage dealt to the player by the other entity.
`isSuicide()` | Checks if the death was a result of suicide.
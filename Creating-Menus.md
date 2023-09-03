**Information:**

- Package: `dev.manere.utils.menu`, `dev.manere.utils.listeners`
- Classes: `MenuBuilder.java`, `MenuButton.java`, `MenuButtonListener.java`, `MenuListener.java`

***

The `MenuBuilder` class is a utility class for creating and managing menus in Bukkit/Spigot plugins. It provides methods for building and customizing menus, adding buttons, and handling interactions.

The `MenuButton` class represents a clickable button that can be added to a menu created with `MenuBuilder`. It allows attaching event listeners to respond to button clicks.

The `MenuButtonListener` interface defines the contract for classes that handle button click events. Classes implementing this interface can be assigned as listeners to `MenuButton` objects.

The `MenuListener` class is a listener that detects and handles inventory click events within menus created with `MenuBuilder`. It dispatches button click events to registered `MenuButtonListener` instances.

**Usage Examples:**

```java
MenuBuilder menu = new MenuBuilder("Yet Another Manered Utility", 54)
    .setBorder(
        new MenuButton(
            new ItemBuilder(Material.BLACK_STAINED_GLASS_PANE).setName("")
        ).withListener(event ->
            event.setCancelled(true)
        ),

        "X X X X X X X X X",
        "X . . . . . . . X",
        "X . . . . . . . X",
        "X . . . . . . . X",
        "X . . . . . . . X",
        "X X X X X X X X X"
    )

    .setButton(
        20,
        new MenuButton(new ItemBuilder(Material.DIAMOND)
            .setLore("Click me!")
            .setAmount(64)
        ).withListener(event -> {
            event.setCancelled(true);
            event.getWhoClicked().sendMessage("You clicked the diamond so you have been given 64 diamonds!");

            event.getWhoClicked().getOpenInventory().getBottomInventory().addItem(new ItemStack(Material.DIAMOND, 64));
        })
    )

    .setItem(22, new ItemBuilder(Material.NETHERITE_INGOT).setName("Were you expecting more? Too bad. This doesn't have any click listener."))

    .fill(
        new MenuButton(new ItemBuilder(Material.BARRIER)).withListener(event -> {
            event.setCancelled(true);
            event.getWhoClicked().closeInventory();
        }),
        ". . . . . . . . .",
        ". . . . . . . . .",
        ". . . . . . X . .",
        ". . . . . . . . .",
        ". . . . . . . . .",
        ". . . . . . . . ."
    );

menu.open(player);
```

**All Methods:**

1. MenuButton:

Method | Description
:-- | :--
`withListener(MenuButtonListener listener)` | Sets a listener for the MenuButton.
`getItem()` | Gets the ItemBuilder associated with the MenuButton.
`getListener()` | Gets the listener associated with the MenuButton.

2. MenuBuilder:

Method | Description
:-- | :--
`setButton(int slot, MenuButton button)` | Sets a button at the specified slot in the menu.
`setItem(int slot, ItemBuilder item)` | Sets an item at the specified slot in the menu.
`getSize()` | Gets the size (number of slots) of the menu.
`getTitle()` | Gets the title of the menu.
`open(Player player)` | Opens the menu for a specific player.
`setBorder(MenuButton borderItem, String... borderPatterns)` | Sets a border around the menu using a MenuButton and a pattern.
`fill(Object filler, String... pattern)` | Fills the menu slots with a specified filler object based on a pattern.
`getItem(int slot)` | Gets the ItemBuilder at a specific slot in the menu.
`getButton(int slot)` | Gets the MenuButton at a specific slot in the menu.
`getSlotByButton(MenuButton button)` | Gets the slot of a MenuButton within the menu.
`getSlotByItem(ItemBuilder item)` | Gets the slot of an ItemBuilder within the menu.
`getInventory()` | Retrieves the Bukkit Inventory associated with this MenuBuilder.
**Information:**
- Package `dev.manere.utils.item`
- Class `ItemBuilder.java`
***
The `ItemBuilder.java` class is used for building customized Item Stacks and provides methods for setting display name, lore, enchantments, etc.

**Usage Examples:**
```java
ItemStack customItem = new ItemBuilder(Material.DIAMOND_SWORD)
            .setName("Legendary Sword")
            .addEnchant(Enchantment.DAMAGE_ALL, 5)
            .setLore("A sword of immense power.", "Said to be forged by the gods.")
            .addFlag(ItemFlag.HIDE_ENCHANTS)
            .setUnbreakable()
            .setCustomModelData(123)
            .build();

player.getInventory().addItem(customItem);
```

**All Methods:**

Method | Description
:-- | :--
`clone()` | Creates a clone of this ItemBuilder.
`setName(String name)` | Sets the display name of the ItemStack.
`addUnsafeEnchantment(Enchantment enchantment, int level)` | Adds an unsafe enchantment to the ItemStack.
`removeEnchantment(Enchantment enchantment)` | Removes an enchantment from the ItemStack.
`setSkullOwner(String owner)` | Sets the skull owner for a skull ItemStack.
`addEnchant(Enchantment enchantment, int level)` | Adds an enchantment to the ItemStack.
`addEnchantments(Map<Enchantment, Integer> enchantments)` | Adds a map of enchantments to the ItemStack.
`setLore(String... lore)` | Sets the lore of the ItemStack.
`setLore(List<String> lore)` | Sets the lore of the ItemStack.
`removeLoreLine(String line)` | Removes a line of lore from the ItemStack based on the text of the line.
`removeLoreLine(int index)` | Removes a line of lore from the ItemStack based on the index of the line.
`addLoreLine(String line)` | Adds a new line of lore to the end of the ItemStack's lore.
`addLoreLine(String line, int pos)` | Adds or replaces a line of lore at a specific position.
`setAmount(int amount)` | Sets the amount of the ItemStack.
`setDurability(int durability)` | Sets the durability of the ItemStack.
`addFlag(ItemFlag flag)` | Adds an ItemFlag to the ItemStack.
`removeFlag(ItemFlag flag)` | Removes an ItemFlag from the ItemStack.
`addGlow()` | Adds a glow effect to the ItemStack.
`removeGlow()` | Removes the glow effect from the ItemStack.
`setUnbreakable()` | Sets the ItemStack to be unbreakable.
`setCustomModelData(int data)` | Sets the custom model data of the ItemStack.
`setMeta(ItemMeta itemMeta)` | Sets the meta of the ItemStack.
`getMeta()` | Gets the ItemMeta that is being built.
`from(ItemStack itemStack)` | Creates an ItemBuilder from an existing ItemStack.
`build()` | Builds and returns the final ItemStack.
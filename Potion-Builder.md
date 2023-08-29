**Information:**
- Package `dev.manere.utils.item`
- Class `PotionBuilder.java`
***
The `PotionBuilder.java` class is used for building custom potion items with different potion effects.

**Usage Examples:**
```java
ItemStack potion = new PotionBuilder(Material.SPLASH_POTION)
    .addEffect(new PotionEffect(PotionEffectType.SPEED, 1800, 2), true)
    .setMeta((potionMeta) -> potionMeta.setColor(Color.fromRGB(245, 200, 66)))
    .build();
        
player.getInventory().addItem(potion);
```

**All Methods:**

Method | Description
:-- | :--
`setMeta(Consumer<PotionMeta> consumer)` | Sets custom metadata for the potion.
`addEffect(PotionEffect effect, boolean override)` | Adds a custom potion effect to the potion.
`getConsumablePotion()` | Creates a PotionBuilder instance for a consumable potion item.
`build()` | Builds and returns the final potion ItemStack with applied metadata.
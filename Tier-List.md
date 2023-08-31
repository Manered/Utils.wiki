**Information:**

- Packages `dev.manere.utils.tierlist.*`, `dev.manere.utils.tierlist.data`, `dev.manere.utils.tierlist.gamemode`
- Classes `PlayerInfo.java`, `TierList.java`
- Enums: `GameMode.java`

***

The `PlayerInfo` class represents player information obtained from an external API (https://mctiers.com/api/profile/<uuid>) for tier list data.

The `TierList` class represents tier list data obtained from an external API (https://mctiers.com/api/).

The `GameMode` enum represents all the game-modes in the official tier-list.

**Usage Examples:**

```java
public final class TiersPlugin extends JavaPlugin {
    private static final HttpClient client = HttpClient.newHttpClient();

    private static final Map<UUID, String> tiers = new HashMap<>();

    @Override
    public void onEnable() {
        reloadTiers();
    }

    public static void reloadTiers() {
        String mode = GameMode.VANILLA.toString().toLowerCase(Locale.ROOT);
        TierList.get(client, mode)
                .thenAccept(tl -> {
                    tiers.clear();
                    tiers.putAll(tl.getTiers());
                })
                .exceptionally(t -> null);
    }

    @Nullable
    public static String getPlayerTier(UUID uuid) {
        if (tiers.containsKey(uuid)) {
            String foundTier = tiers.get(uuid);
            String color = getTierColor(foundTier);
            return color + foundTier;
        } else {
            return null;
        }
    }

    private static String getTierColor(String tier) {

        return switch (tier) {
            case "HT1" -> "#FF0000"; // red
            case "LT1" -> "#FFB6C1"; // light pink
            case "HT2" -> "#FFA500"; // orange
            case "LT2" -> "#FFE4B5"; // light orange
            case "HT3" -> "#DAA520"; // goldenrod
            case "LT3" -> "#EEE8AA"; // pale goldenrod
            case "HT4" -> "#006400"; // dark green
            case "LT4" -> "#90EE90"; // light green
            case "HT5" -> "#808080"; // grey
            case "LT5" -> "#D3D3D3"; // pale grey
            default -> "#708291"; // DEFAULT: pale grey
        };
    }
}
```

**All Methods:** (GameMode doesn't have any methods as it's an enum so it's not going to be shown here)
1. PlayerInfo:

Method | Description
:-- | :--
`get(HttpClient client, UUID uuid)` | Retrieves player information asynchronously from the specified endpoint. (`https://mctiers.com/api/profile/<uuid>`)
`uuidStr(UUID uuid)` | Converts a UUID to its hexadecimal representation as a String.

2. TierList:

Method | Description
:-- | :--
`get(HttpClient client, String mode)` | Retrieves tier list information asynchronously from the specified endpoint. (`https://mctiers.com/api/tier/<uuid>?count=32767`)
`getTiers()` | Retrieves a map of player UUIDs and their corresponding tiers.
`uuidStr(String s)` | Converts a hexadecimal string representation to a UUID.
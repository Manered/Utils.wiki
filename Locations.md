**Information:**
- Package `dev.manere.utils.location`
- Class `LocationUtils.java`
***
The `LocationUtils.java` class is a utility class for performing operations and checks related to locations and coordinates.

**Usage Examples:**
```java
Location center = new Location(world, 0, 0, 0);
double radius = 10.0;

List<Player> playersInRadius = LocationUtils.getPlayersInRadius(this, center, radius);
List<Player> playersNearTarget = LocationUtils.getPlayersNearPlayer(this, target, radius);

target.sendMessage("Players in radius:");
for (Player player : playersInRadius) {
    target.sendMessage(player.getName());
}

target.sendMessage("Players near you:");
for (Player player : playersNearTarget) {
    target.sendMessage(player.getName());
}
```

**All Methods:**

isBetween(int a, int b, int numberToCheck) | Checks if a given integer value is between two other integer values.
-- | --
isBetween(int a, int b, int numberToCheck, boolean inclusive) | Checks if a given integer value is between two other integer values with optional inclusiveness.
locIsBetween(Location a, Location b, Location locToCheck) | Checks if a given Location is within the bounding box defined by two other Locations.
getPlayersInRadius(JavaPlugin plugin, Location center, double radius) | Retrieves a list of players within a certain radius of a specified location.
getPlayersNearPlayer(JavaPlugin plugin, Player targetPlayer, double radius) | Retrieves a list of players within a certain radius of a target player.
getDistance(Location loc1, Location loc2) | Calculates the distance between two locations.
serializeLocation(Location location) | Serializes a location into a string representation.
deserializeLocation(String serialized) | Deserializes a location from a string representation.

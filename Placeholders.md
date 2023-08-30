**Information:**

- Package `dev.manere.utils.placeholder`
- Classes `PlaceholderBuilder.java, PlaceholderUtils.java`

_**This is not related to PlaceholderAPI in any way. This is just a alternative to using replace() or replaceAll() on a string.**_

This time we're going over 2 classes instead of just one per wiki page

The main difference with these 2 classes is that one uses a builder structure, the other one doesn't.

***

The `PlaceholderBuilder` and `PlaceholderUtils` classes provide alternatives of string concatenation.

**Usage Examples:**
```java
String text = new PlaceholderBuilder()
    .fromText("Hello, {name}! ~ {serverAddress}")
    .placeholder("name", player.getName())
    .placeholder("serverAddress", "hypixel.net")
    .build();

PlaceholderUtils.fill("You have {0} new messages and {1} notifications.", 3, 5);
```

**All Methods**:

1. PlaceholderUtils:

Method | Description
:--- | :---
`fill(String text, String... replacements)` | Replaces indexed placeholders in the given text with the provided replacements.

2. PlaceholderBuilder:

Method | Description
:--- | :---
`fromText(String text)` | Sets the base text to work with.
`placeholder(String placeholder, String replacement)` | Adds a placeholder and its replacement to the map.
`build()` | Builds the text by replacing placeholders with their respective replacements.
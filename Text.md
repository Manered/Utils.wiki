**Information:**

- Packages `dev.manere.utils.text.*`, `dev.manere.utils.text.color`, `dev.manere.utils.text.font`
- Classes `ColorUtils.java`, `SmallFontConverter.java`

***

The `ColorUtils.java` class provides methods to color Strings / Texts

The `SmallFontConverter` is self explanatory - converts `normal font` to `sᴍᴀʟʟ ғᴏɴᴛ / sᴍᴀʟʟ ᴄᴀᴘs ғᴏɴᴛ`

**Usage Examples:**

```java

/**
 * ColorUtils
 */
player.sendMessage(ColorUtils.colorOld("&cHello this uses the method #00ff00colorOld() from &lColorUtils."));

player.sendMessage(ColorUtils.colorHex("<#d4b153>Warning: <#e0d09d>This method only translates HEX Colors."));

player.sendMessage(ColorUtils.color("<#d4b153>Warning: <#e0d09d>This method translates <red><bold>STANDARD COLOR CODES <#e0d09d>and HEX Colors."));


/**
 * SmallFontConverter
 */
String smallFontText = SmallFontConverter.toSmallFont("This reminds me of MCCIsland and Tubnet. They also use small caps font in their chat!")

// Outputs "ᴛʜɪs ʀᴇᴍɪɴᴅs ᴍᴇ ᴏғ ᴍᴄᴄɪsʟᴀɴᴅ ᴀɴᴅ ᴛᴜʙɴᴇᴛ. ᴛʜᴇʏ ᴀʟsᴏ ᴜsᴇ sᴍᴀʟʟ ᴄᴀᴘs ғᴏɴᴛ ɪɴ ᴛʜᴇɪʀ ᴄʜᴀᴛ!"
player.sendMessage(smallFontText);

```

**All Methods:**

1. SmallFontConverter:

Method | Description
:-- | :--
`toSmallFont(String text)` | Converts a given text to its small font representation.

2. ColorUtils:

Method | Description
:-- | :--
`colorOld(String text)` | Translates the color codes in a string to the appropriate format for display.
`colorHex(String text)` | Translates hexadecimal color code placeholders in the input string to actual ChatColor values.
`colorOld(String... lore)` | Translates an array of strings containing color codes to the appropriate format for display.
`color(String text)` | Replaces color code placeholders in the input string with actual ChatColor values. Also translates standard Minecraft color codes.
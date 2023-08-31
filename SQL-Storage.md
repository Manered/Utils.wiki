**Information:**

- Package: `dev.manere.utils.storage.sql`
- Classes: `SQLAuth.java`, `SQLConnector.java`, `SQLTableBuilder.java`
- Enums: `SQLDataType.java`

***

The `SQLAuth` class represents authentication details for connecting to an SQL database.

The `SQLConnector` class is a utility class for connecting to an SQL database.

The `SQLDataType` enum represents various SQL data types.

The `SQLTableBuilder` class is a utility class for building SQL table creation statements.

**Usage Examples:**

```java
// Create authentication object
SQLAuth auth = new SQLAuth("localhost", 3306, "myuser", "password", "mydb");
        
// Create SQL connection
SQLConnector connector = new SQLConnector(auth);
connector.connect();
        
// Build CREATE TABLE statement
SQLTableBuilder builder = new SQLTableBuilder("users")
    .addColumn("id", SQLDataType.INT, true, null)
    .addColumn("name", SQLDataType.VARCHAR, false, "", 255)
    .setPrimary("id");
                
// Execute CREATE TABLE
connector.update(builder.build());
        
// Insert data
connector.update("INSERT INTO users VALUES (1, ' + player.getName() + ')");
        
// Query data
ResultSet results = connector.query("SELECT * FROM users");
        
// Process query results
while (results.next()) {
    int id = results.getInt("id");
    String name = results.getString("name");
    System.out.println(id + ": " + name);
}
        
// Close connection
connector.close();
```

**All Methods:** (SQLAuth has no methods, only constructors and fields, SQLDataType is an enum and has no methods.)

1. SQLConnector:

Method | Description
:-- | :--
`connect()` | Connects to the SQL database using the provided authentication details.
`close()` | Closes the database connection if it is open.
`hasConnection()` | Checks if the database connection is open.
`getConnection()` | Returns the current database connection.
`update(String sql)` | Executes an SQL update query.
`query(String sql)` | Executes an SQL query and returns the result set.

2. SQLTableBuilder:

Method | Description
:-- | :--
`addColumn(@Nonnull String name, @Nonnull SQLDataType type, boolean notNull)` | Adds a column to the table with default attributes.
`addColumn(@Nonnull String name, @Nonnull SQLDataType type, boolean notNull, Object defaultValue)` | Adds a column to the table with specified attributes and a default value.
`addColumn(@Nonnull String name, @Nonnull SQLDataType type, boolean notNull, Object defaultValue, Object... params)` | Adds a column to the table with specified attributes.
`setPrimary(@Nonnull String columnName)` | Sets the primary key column for the table.
`build()` | Builds the SQL CREATE TABLE statement.
`format(@Nonnull String string)` | Returns a string with `(null` replaced to `(`
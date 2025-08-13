### SQLiteConnection ConnectSQLite(const char path)

Returns a connection with the specified database. Remember to `Close()` after finishing using it.

### SQLiteCommand CreateSQLiteCommand(const char sql, SQLiteConnection conn)

Preparing a SQL statement with the specified database, no matter whether it requires preparing.

* `sql` is the SQL statement.
* `conn` is the database connection.
* Returns a command that is ready for being executed.
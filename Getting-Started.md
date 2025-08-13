> [!IMPORTANT]
> This page simply demonstrates how to use AngelSQLite. If it does not contain the content you need, it is better to read [documentation of classes](Classes-and-functions).

## Installing the plugin

1. Downloading AngelSQLite here: https://github.com/ZiYueCommentary/AngelSQLite/releases

1. Extracting files into your UERM server root directory.

1. Adding `AngelSQLite.as` to your scripts in `server.cfg`.

## Connecting the database

```angelscript
SQLiteConnection conn = ConnectSQLite("sqlite.db");

...some logic...

conn.Close();
```

[`SQLiteConnection`](Classes-and-functions#sqliteconnection) represents a connection with SQLite database, you can use it for many times or just create more connections. 

`sqlite.db` is the path of your database.

Remember to [`Close()`](Classes-and-functions#void-close) the connection when you finish using it.

## Creating a table

```angelscript
SQLiteCommand command = CreateSQLiteCommand("CREATE TABLE players (userid INTEGER default 0 primary key, name TEXT);", conn);
command.ExecuteNonQuery();
command.Finalize();
```

This creates a table called `players`, with a primary key `userid` and a column `name`. Note that `conn` is the connection that you have created before. You can use this template to insert rows into your table.

[`ExecuteNonQuery()`](Classes-and-functions#int-executenonquery) executes the command without receiving results.

Remember to [`Finalize()`](Classes-and-functions#void-finalize) the command when you finish using it.

## Querying data

```angelscript
SQLiteCommand command = CreateSQLiteCommand("SELECT * FROM players;", conn);
SQLiteDataReader reader = command.ExecuteReader();
while(reader.Read())
{
    int userid = reader.GetInt("userid");
    string name = reader.GetText("name");
    print("User ID: " + userid + ", Name: " + name + ");
}
reader.Close();
command.Finalize();
```

This queries all the users in `players` table. Note that `conn` is the connection that you have created before.

[`ExecuteReader()`](Classes-and-functions#sqlitedatareader-executereader) returns a [`SQLiteDataReader`](Classes-and-functions#sqlitedatareader) object for reading the query result. When invoking [`reader.Read()`](Classes-and-functions#bool-read), it advances the `SQLiteDataReader` to the next record. It returns `true` if there are more rows, otherwise `false`.

[`reader.GetInt`](Classes-and-functions#int-getintint-indexfloat-getfloatint-indexconst-char-gettextint-index) can read an integer column value by column name or index. The same goes for others. Note that the index starts with 1.

Remember to [`Close()`](Classes-and-functions#void-close-1) the reader when you finish using it.

## Prepared statements

```angelscript
SQLiteCommand comm = CreateSQLiteCommand("INSERT INTO players (userid, name) VALUES (@id, @name);", conn);
comm.BindParameter("@id", 123456);
comm.BindParameter("@name", "EasyT_T");
comm.ExecuteNonQuery();
comm.BindParameter("@id", 789012);
comm.BindParameter("@name", "ZiYueCommentary");
comm.ExecuteNonQuery();
comm.Finalize();
```

This prepared statement inserts two rows into the `players` table. Note that `conn` is the connection that you have created before. The statement is prepared when invoking [`CreateSQLiteCommand`](Classes-and-functions#sqlitecommand-createsqlitecommandconst-char-sql-sqliteconnection-conn). You can use [`BindParameter`](Classes-and-functions#void-bindparameterint-index-int-valuevoid-bindparameterint-index-float-valuevoid-bindparameterint-index-const-char-value) to bind parameters, by column name or index. Note that the index starts with 1.

After executing `ExecuteNonQuery()`, the parameters of the statement are rested, and ready for bind again. If you are using `ExecuteReader()`, the parameters will be reset when you invoking `reader.Close()`.

#### SQLite Database Kit

To use this kit you need a little knowledge of SQL language

To use this kit, firstly you need create a global variable named "db" in the main class of your plugin:

    static DataBaseManager db;

You needs too generate the data folder/Config folder of your plugin, his kit has a little bug that doesn't allow to create the plugin configs folder. Is ´possible generate this folder with a config file .yml

After this, in your onEnable function you need to initialize the database, for this insert this code in your onEnable()

    MainClass.db = new SQLite(this, "SQLite file name");

SQLite like most of databases use tables and columns, so we need make it, this kit offer to you a method very easy to make tables, with this code:

    MainClass.db.createTables(tablename, columns);

"Tablename" is the name of your table, and the columns is the columns name and yours arguments, like "VARCHAR(25) PRIMARY KEY NOT NULL UNIQUE" or "BIGINT NOT NULL DEFAULT 0"

In this example i make a table for a auth system:

![](https://imgur.com/M5vuwZD.png)

We need too a method to access this database with other class, after of all, Java is a Object Oriented Programming Language, to make this we can create a function that direct to own database:

    public static DataBaseManager getDatabase() {
           return db;
    }

With this, your database file has done and ready, and let's go see the other functions of this kit:

 

runCustomSQL(String sqlCommand)

This function run a custom SQL procedure, but this can't get a value, only set in database

 

replaceInTable(String table, String columns, String data)

This function replace values on a table, if the PRIMARY KEY already exists, and insert a new value if the PRIMARY KEY does't exist

"data" is the new value to set or replace in the columns.

EXAMPLE:


![](https://imgur.com/J8eISLQ.png)

This example use the table "resgistro" create previously, so in this code i make:

Insert the playername "Andrey" in the "PlayerName" column

Insert the password "4654656" in the "password" column

Insert "dasdsa@teste.com" in the "email" column

OBS: All of this value is a VARCHAR, so to get this values, is need use the "getStringTableColumn" function

 

getFloatTableColumn(String primarykey, String columnname, String table)

This function return a Float data

 

getIntTableColumn(String primarykey, String columnname, String table)

This function return a int data

 

getStringTableColumn(String primarykey, String columnname, String table)

This function return a string value

 

getBooleanTableColumn(String primarykey, String columnname, String table)

This function return a boolean value

 

WHERE:

"table" is the name of your table,

"columname" is the name of the column

"Primary key" is the value of the primary key value in the database

 
## Testing the database

Have two ways to test your database SQLite:

first is using the SQLiteStudio and using the procedure "SELECT * FROM tablename;"

second is creating a table, inserting values in it, and geting this values and showing in the console, for this you final code is like this:


![](https://imgur.com/27HJoKe.png)

And on run your plugin with this code, you can see this in server console:

![](https://imgur.com/JQlU4jO.png)

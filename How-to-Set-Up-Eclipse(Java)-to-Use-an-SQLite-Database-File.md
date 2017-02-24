# What is SQLite?
SQLite is an offline database management system to put in simple terms. What makes it different from SQL is that there does not have to be a constant online connection for a user to access the database. This is because the database information is stored in a file which I will provide.

# Download the necessary files
First off, you'll want to download the following files: [Database Manager Class](https://github.com/mkerr64/9bitDev/tree/master/Java%20Files), [SDBC Driver](https://github.com/mkerr64/9bitDev/blob/master/sqlite-jdbc-3.8.7.jar), and [SQLite database file](https://github.com/mkerr64/9bitDev/blob/master/user_data.db) 

# Where to place the files
## The Database File(user_data.db)
Place this in the src folder for the Java project

## The SQLite Jar File(sqlite-jdbc-3.8.7.jar)
1. Right click the Java project folder
2. Build Path -> Configure Build Path...
3. Add External Jars
4. Navigate to where you saved the Jar file

# How to use the DatabaseManager class
This class is intended to provide the tools to access and modify the database file. For example, you can add a new user, remove a user, add a new transactions, etc. 
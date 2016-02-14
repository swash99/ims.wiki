# Overview
The goal of this page is to detail the high-level architecture and component-level design of PHP library layout, specifically interfacing with the database. The existing PHP code will be refactored to conform to this design and it should largely be a matter of moving things around a bit. 

# Background Knowledge
Some background knowledge would be helpful in understanding and implementing this wiki content. It is recommended to read the following:

* [Code Refactoring](https://en.wikipedia.org/wiki/Code_refactoring)
* [Object-oriented Design](https://en.wikipedia.org/wiki/Object-oriented_programming)
* [PHP Object-oriented Programming](http://php.net/manual/en/language.oop5.php)  


# Design
Component-level PHP design is detailed here.

## Location
The database specific PHP libraries should be pulled out into a separate folder called **database**(?). Folder name is subject to change if a better one is decided upon. The database schema file should also be moved into this folder so all database related files are located in one place.

## Class Hierarchy
The PHP code interacting with individual tables will be designed in an inheritance class model.

### Naming Convention
* Each class will be named according to the table it is responsible for querying.
* Capitalized first letter for each word in class name. Example:  UserTable
* Each class will be in a separate file. The file name will contain the same words as the class name, except in lowercase and separated by underscores. Example: user_table.php

### Base Class
The base class will contain the connection variables for the database and a method to perform a query and return its result.

    class DatabaseTable {
        # Database connection parameters
        private static $servername = "servername";
        private static $username = "username";
        private static $password = "password";
        private static $dbname = "database_name";

        # Handles connection
        private static $conn = null;

        # Method to be used for querying by derived classes
        final protected static function query($sql) {
            if (DatabaseTable::$conn == null) {
                DatabaseTable::$conn = new mysqli(DatabaseTable::$servername, DatabaseTable::$username,
                                                  DatabaseTable::$password, DatabaseTable::$dbname);
                if(DatabaseTable::$conn->connect_error){
                    die("Connection failed: " .DatabaseTable::$conn->connect_error);
                }
            }

            return $conn->query($sql);
        }
    }

### Database Table Class
Each class used to interact with a database table will inherit from the base class. The methods should be made static so an instantiated object is not needed to access them.

    class UserTable extends DatabaseTable {
        # Used to make the query($sql) call simpler otherwise
        # you will keep having to use parent::query($sql)
        private function query($sql) {
            return parent::query($sql);
        }

        static public function add_new_user($username, $password) {
            $sql = "query to add new user...";
            # Call the UserTable query() method
            $result = query($sql);
        }
    }

**Usage:**

    UserTable::add_new_user("user", "password");

### Error Handling
[PHP Exceptions](http://php.net/manual/en/language.exceptions.php) should be used where an error message needs to be returned instead of a simple true/false boolean value. Use try/catch blocks when a function which can possibly throw an exception is called and handle errors appropriately in the local context of where the function call.
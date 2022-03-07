Thank you for choosing **jSQL**!

jSQL is a locally instantiated database for Node.js. It provides the functionalities of a database, unique to a single project, meaning that no configuration from one project will affect another one.

# Directory

- [Installation](#Installation) - How to install jSQL
- [Initialization](#Initialization) - How to initialize jSQL
- [Execution](#Execution) - Registering a database directory
- [Syntax](#Syntax) - jSQL syntax
- [Conditions](#Conditions) - jSQL condition syntax
- [Servers](#Servers) - Set up a jSQL server and client
- **[Restrictions](#Restrictions) - What can and cannot be done**

## Installation

To install jSQL, paste the following command into the terminal at your Node.js project's root folder.

```
npm install --save DenDen747/jSQL
```

## Initialization

Create an empty directory that will act as the database.

Import jSQL.

```javascript
const jSQL = require("jsql");
```

Register the database within the application. The parameter of the ``Database`` constructor must be a full path.

```javascript
const jSQL = require("jsql");

const database = new jSQL.Database(__dirname + "/database");
```

An optional boolean can be bassed in the ``Database`` constructor which turns backup on. When backup is on, every time a query is executed, it is logged in a ``query.log`` file in the database. Each log has an ID attached. It also creates a ``backups`` folder in the database if it doesn't exist, and puts the backup of the database excluding all directories and files named ``query.log`` in the ``backups`` folder with the according ID. The backup corresponding to the ID in the ``query.log`` file is saved as what the database looked like **before** the statement got executed. A database with backup on can be declared like this:

```javascript
const jSQL = require("jsql");

const database = new jSQL.Database(__dirname + "/database", true);
```

## Execution

The ``execute`` function lets you execute queries on the database. jSQL uses [special syntax](#Syntax).

To execute a statement or a query, you have to do the following. ``query`` is a string.

```javascript
database.execute(query);
```

## Syntax

jSQL has special syntax. It's more organized than traditional SQL syntax, and it's faster. Arguments are separated using "|".

### Statement / Query Syntax

Creating a schema with the name "main":

```
+|schema|'main'
```

Deleting a schema with the name "main":

```
-|schema|'main'
```

Renaming a schema from "sc1" to "sc2":

```
^|schema|'sc1'|'sc2'
```

Creating a table with the name "accounts" in a schema with the name "main":

```
+|table|'main'|'accounts'
```

Deleting a table with the name "accounts" in a schema with the name "main":

```
-|table|'main'|'accounts'
```

Renaming a table from "accounts" to "profiles" in a schema with the name "main":

```
^|table|'main'|'accounts'|'profiles'
```

Inserting an object ([restrictions](#Restrictions) apply to naming) into a table with the name "accounts" in a schema with the name "main":

```
+|'main'|'accounts'|{'username': 'user1', 'password': 'pass1'}
```

Deleting everything in a table with the name "accounts" in a schema with the name "main":

```
-|'main'|'accounts'
```

Deleting everything under a [condition](#Conditions) in a table with the name "accounts" in a schema with the name "main":

```
-|'main'|'accounts'|{ "username": [["user1"], [true]] }
```

Updating everything in a table with the name "accounts" in a schema with the name "main" to set "username" equal to "admin". A field can be set to ``undefined`` to delete it:

```
^|'main'|'accounts'|{ "username": "admin" }
```

Updating everything under a [condition](#Conditions) in a table with the name "accounts" in a schema with the name "main" to set "username" equal to "admin" where it is "user1". A field can be set to ``undefined`` to delete it:

```
^|'main'|'accounts'|{ "username": "admin" }|{ "username": [["user1"], [true]] }
```

Getting everything in a table with the name "accounts" in a schema with the name "main":

```
.|'main'|'accounts'
```

Getting everything under a [condition](#Conditions) in a table with the name "accounts" in a schema with the name "main" where "username" is "user1":

```
.|'main'|'accounts'|{ "username": [["user1"], [true]] }
```

### Conditions

A "conditions" parameter is just a json object with certain parameters in it.

``AND`` statements are wrapped in ``"&": {}``.

``OR`` statements are wrapped in ``"/": {}``.

A condition parameter is represented using a key and a **two-dimensional** array.

The following is equivalent to ``WHERE username="user1";``. The boolean says if the corresponding value is ``=`` or ``!=``.

```json
{
  "username": [ [ "user1" ], [ true ] ]
}
```

If there are multiple conditions under the same key, they're embedded into the two-dimensional array.

The following is equivalent to ``WHERE username="user1" OR username="user2;``.

```json
{
  "/": {
    "username": [ [ "user1", "user2" ], [ true, true ] ]
  }
}
```

The following is equivalent to ``WHERE username="user1" AND (password="pass1" OR password="pass2" OR email!="user1@example.com")``.

```json
{
  "&": {
    "username": [ [ "user1" ], [ true ] ],
    "/": {
      "password": [ ["pass1", "pass2" ], [ true, true ] ],
      "email": [ [ "user1@example.com" ], [ false ] ]
    }
  }
}
```

If a multidimensional object is to be referenced, use a "." to separate the layers.

```json
{
  "details.email": [ [ "user1@example.com" ], [ true ] ]
}
```

## Servers

jSQL can be set up as a Node.js server.

```javascript
const jSQL = require("jsql");

const database = new jSQL.Database(__dirname + "/database");

const server = new jSQL.Server(database, 1540);

server.start();
```

The ``jSQL.Server`` constructor takes two parameters. The first one is the database you'd like to serve, and the second one is the port to serve it on. **When ran, statements can be executed from the command line.** By default, there is a root user, found in ``server-config.json``. More users can be added in there. Each user has a ``connect`` field, which can be filled with the IP addresses that you want that user to be able to connect from. By default, root has "'localhost'". To allow multiple IP addresses, the following can be used: "'localhost', '64.233.160.0', '66.102.0.0'". "'%'" can be used to allow a connection using that user from **any** IP address.

To connect using a client, do the following:

```javascript
const jSQL = require("jsql");

const connector = new jSQL.Connector("localhost", 1540, "root", "root");
```

The ``jSQL.Connector`` constructor takes 4 parameters. The first is the server address, the second is the port, the third is the username, and the fourth is the password.

To execute statements, do the following:

```javascript
connector.execute("+|table|'main'|'accounts'");
```

To execute queries and handle responses, do the following:

```javascript
connector.execute(".|'main'|'accounts'").then((accounts) => {
    console.log(accounts);
});
```

when executing a query, the ``execute`` function returns a promise, containing the result set.

## Restrictions

- Columns/keys **cannot** have "." in their name, as the period is reserved for multidimensional object referencing.
- If using ``jSQL.Server``, **Do not** use "~" in any names, as the tilda is reserved for server-client communication.
- If using ``jSQL.Server``, Schemas **cannot** be named "server-config".
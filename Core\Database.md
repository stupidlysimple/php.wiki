## Database
The Core\Database is a database connector and a facade for ```Illuminate\Database\Capsule\Manager```, the one that have been used in [Laravel](https://laravel.com/docs/5.2/database). Will return the database manager (the Capsule) upon calling the method ```Core\Database::connect()```.

This is an example on how you will connect and querying to the database:
```php
$database = Core\Database::connect();
$user = $database->table('users')->where('id',1)->get();
```

#### Table of Contents
| No | Title                  |
|----|------------------------|
| 1  | Configure the Database |
| 2  | Database Queries (SELECT, INSERT, UPDATE, DELETE)       |
| 3  | Query Builder |
| 4  | Selects |
| 5  | Joins         |
| 6  | Model                  |

Since we use Laravel's database manager, you can [head to this page](https://laravel.com/docs/5.2/database) to read their documentations as well.

Configure the Database
------

```
return 
[
  'enabled'   => false,
  'settings'  => 
  [
    'host'      => 'localhost',
    'driver'    => 'mysql',
    'database'  => 'dss',
    'username'  => 'root',
    'password'  => 'root',
    'charset'   => 'utf8',
    'collation' => 'utf8_unicode_ci',
    'prefix'    => '',
  ]
];
```

#### Explanation:
* **enabled** - choose whether you want to connect the database on boot
* **host** - your database server
* **driver** - the database driver: mysql, sqlsrv (Microsoft SQL), sqlite
* **database** - the database name
* **username** - the username
* **password** - the password
* **charset** - database character set
* **collation** - database collation
* **prefix** - the database prefix

[(back to top)](#table-of-contents)

Raw Queries
------
This will guide you on how to run raw queries on the database using the ```Database``` facade.

#### Use Core\Database
Make sure that on the very beginning of the file, you ```use``` the ```Core\Database```

```php
use Core\Database;
```

#### Select
Running a ```select``` statement (returns rows from the select statement):
```php
$result = Database::select('SELECT * from users');
// array of rows
```

or with named bindings:

```php
$result = Database::select('SELECT * from users where id = :id', ['id' => 1]);
// array of rows
```

#### Insert
Running an ```insert``` statement (returns number of rows inserted):

```php
$inserted = Database::insert('insert into users (username) values ("Dayle")');
// return 1
```

or with named bindings:

```php
$inserted = Database::insert('insert into users (id, username) values (?, ?)', [2, 'Dayle']);
// return 1
```

#### Update 
Running an ```update``` statement (returns number of rows affected):

```php
$updated = Database::update('update users set votes = 100 where username = "John"');
// return 1
```

or with named bindings:

```php
$updated = Database::update('update users set votes = :votes where username = :username', ['votes' => 200, 'username' => 'John']);
// return 1
```

#### Delete 
Running a ```delete``` statement (returns number of rows affected):

```php
$deleted = Database::delete('delete from users where username = "John"');
// return 1
```

or with named bindings:

```php
$deleted = Database::delete('delete from users where username = ?', ['John']);
// return 1
```

[(back to top)](#table-of-contents)

Query Builder
------
The database query builder provides a convenient, fluent interface to creating and running database queries. It can be used to perform most database operations in your application, and works on all supported database systems. 

We will be able to use the Query Builder by accessing the ```database manager``` in the ```App container```.

#### Retrieving All Rows From a Table
Like raw queries, the ```get``` method returns an array of results where each result is an instance of the object. You may access each column's value by accessing the column as a ```property``` of the object:
```php
$users = $app->database->table('users')->get();

foreach($users as $user){
    echo $user->username;
    echo $user->votes;
}
```

#### Retrieving a Single Row / Column From a Table
```php
$users = $app->database->table('shops');

$shop = $users->where('location' => 'Kuala Lumpur, Malaysia')->first();

echo $shop->name;
```

#### Performing Multiple Where Queries
You can perform a chain of where queries together like this:
```php
$users = $app->database->table('users')->where('username', 'John')->get();
$shops = $app->database->table('users')->where('enabled',true)->where('votes', '>', '100')->get();
```

#### Aggregates
The query builder also provides a variety of aggregate methods, such as count, max, min, avg, and sum. You may call any of these methods after constructing your query:

```php
$users = $app->database->table('users')->count();

$price = $app->database->table('orders')->max('price');
```

[(back to top)](#table-of-contents)
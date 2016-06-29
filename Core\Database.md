## Database Connector
The Core\Database is a database connector for ```Illuminate\Database\Capsule\Manager```. It will return the database manager (the Capsule) upon calling the method ```Core\Database::connect()```

This is an example on how you will connect and querying to the database:
```php
$database = Core\Database::connect();
$user = $database->table('users')->where('id',1)->get();
```

#### Table of Contents
| No | Title                 |
|----|-----------------------|
| 1  | Configure the Database |
| 2  | Database Queries      |
| 3  | Model                 |

Since we use Laravel's database manager, you can [head to this page](https://laravel.com/docs/5.2/database) to read their documentations as well.

Configure the Database
------
Configurations are stored in the file ```config/database.php```. Below is the content in the configuration file:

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

[[back to top]](#table-of-contents)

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

Database Queries
------


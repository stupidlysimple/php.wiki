## Viewer
The Viewer will read the HTML file and outputs it to the screen. Viewer will also inject dependencies from the ```Core\App``` and ```Core\Sharer```. See [this file](https://github.com/damnstupidsimple/framework/blob/master/app/Core/Viewer.php#L85).

You can call the viewer in the app/routes.php file by doing this:
```php
Router::get('/', function() {
	Viewer::file('home.php');
});
```

Or from the views folder:
```php
Router::get('/', function() {
	Viewer::file('views/home.php');
});
```

Or you can also pass a data:
```php
Router::get('/', function() {
	Viewer::file('home.php', ['name' => 'John Doe']);
});
```

And later can be displayed on the HTML file:
```html
<html>
	<body><h1>My name is <?= $name; ?></h1></body>
</html>
```

#### Using the App Container in view files:
```html
<html>
	<?php $app->cachemanager->set("name", "John Doe", 600); ?>
	<body><h1>First user: <?= $app->cachemanager->get("name") ?></h1></body>
</html>
```
Let's have a look at database's part of the config : 
```
"database": {
		"host": "sql-gallery.example.com",
		"name": "database_gallery",
		"username": "Username",
		"password": "Password123"
}
```

`host` is the host of your database.

`name` is the name of your database.

`username` is the username to access your database.

`password` is the password to access your database.

For more information of how *exactly* the data is treated, you can have a look at this on [index.php](https://github.com/Olpouin/gallery/blob/master/index.php#L6)
```php
$dsn = "mysql:host={$config['database']['host']};dbname={$config['database']['name']};charset=utf8";
try {
	$db = new PDO($dsn,
		$config['database']['username'],
		$config['database']['password'],
		array(PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION)
	);
} catch (Exception $e) {
	die('Error : '.$e->getMessage());
}
```

**Please name the table where you store the gallery entries "bestiaire".**
The structure of the table is the following : 

`id`, type `int(11)`, with AUTO_INCREMENT, just the ID of the table entries. You shouldn't touch that.

`name`, type `varchar(20)`, which is the name of your new page. You can put uppercases.

`type`, type `varchar(5)`, which is the 1-letter code of the large group.

`groupe`, type `varchar(20)`, which is the sub-group displayed in the navigation. You can put uppercases.

`text`, type `text`, which is all the data about your page.

More informations about `name` and `groupe` in [The sidenav](https://github.com/Olpouin/gallery/wiki/The-sidenav).
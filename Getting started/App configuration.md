After installing Glowie into your server, you must configure your application before starting.

### Config environments
Glowie allows you to have multiple configuration environments for different types of scenarios. This means you just need to edit a single file while switching from development to a production environment and vice-versa. You can also create as many environments as you want.

### Setting the active environment
You can set the current active environment by editing `GLOWIE_ENV` setting in `app/.htaccess`.

_Example_
```apache
# production environment
SetEnv GLOWIE_ENV production
```

### Config file
Your application configs for all environments are stored into `app/config/Config.php` in the following way:

```php
$glowieConfig['environment']['config_name'] = 'value';
```

Where:
- **environment** - The configuration environment which this setting will be applicable.
- **config_name** - The configuration name.
- **value** - The configuration itself.

Available configurations are:

**appFolder**\
The folder (relative to the domain URL) where your app will run from. If your app runs in the root folder, leave this empty. If it runs in a subfolder, specify its path.

_Example_
```php
# myappurl.com/foo
$glowieConfig['production']['appFolder'] = '/foo/'
```

**timezone**\
Timezone to use with PHP `date` functions. Must be a valid PHP timezone.

_Example_
```php
$glowieConfig['production']['timezone'] = 'America/Sao_Paulo';
```

**errorReporting**\
The error reporting level for PHP.

_Example_
```php
$glowieConfig['development']['errorReporting'] = E_ALL;
```

**database**\
Database connection settings (if applicable). Must be an associative array with the following properties:

- **host** - Database host URL.
- **username** - Username to use while connecting to the database.
- **password** - Password to use while autenticating user to the database.
- **db** - Database name to connect to.
- **port** - Database connection port.

_Example_
```php
$glowieConfig['production']['database'] = [
    'host' => 'localhost',
    'username' => 'user',
    'password' => '123',
    'db' => 'glowie',
    'port' => 3306
];
```
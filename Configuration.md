As mentioned in the [[Init class page|Init class]], the first steps are related to the configuration setup.

The configuration properties are specified inside the `config/config.json` file. Here you can write different groups of configuration properties, for example one for `production` time and another one for the `testing`. This is the meaning of the `$development_mode` value inside `hook.php` file.

You need to fill the `config.json` with your informations (database credentials and informations, Telegram Bot API token, and so on). <br>
You can eventually add some fields, like API tokens or something similar, and also other development mode.

This properties are handled by the `ConfigurationHandler` class (inside the `config/` folder), which is a Singleton class to select the correct set of properties based on `$development_mode` parameter, as shown in the following code snippet:
```php
// inside the config/ConfigurationHandler.php file

public static function setInstance(string $development_mode="production") {
  if (self::$_ClassInstance==null) {
    self::$_ClassInstance = new ConfigurationHandler($development_mode);
  }
  return self::$_ClassInstance;
}
```



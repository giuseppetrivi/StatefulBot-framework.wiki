As mentioned in the [[Init class page|Init class]], the first steps are related to the configuration setup.

The configuration properties are specified inside the `config/config.json` file. Here you can write different groups of configuration properties, for example one for `production` time and another one for the `testing`. This is the meaning of the `$development_mode` value inside `hook.php` file.

You need to fill the `config.json` with your informations (database credentials and informations, Telegram Bot API token, etc ...). <br>
You can eventually add some fields, like API tokens or something similar, and also other development mode.



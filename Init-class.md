After completed the installation of the framework and setted the webhook, every bot request (for example, a message sent to the bot) will go firstly to the `hook.php` file. This file contains the autoloaders and this command:
```php
// inside file init/Init.php

$development_mode = "<SOME_MODE>";
Init::initRequestProcessing($development_mode);
```

The `Init` class (inside `init/` folder) is made of static methods and attributes. Its purpose is to have a better maintainability and a clearer breakdown of the steps for starting the processing of a bot's request.

Indeed, the content of the `initRequestProcessing($development_mode)` has the following method calls:
- `initializeConfiguration($development_mode)`: initialize the configuration, better explained in Configuration page (link)
- `initializeDatabase()`: initialize the database, through the configuration informations
- `initializeBotSdk()`: initialize the Telegram Bot SDK object, to read and send the bot's requests
- `initializeUser()`: initialize the User class, useful to manage the request status
- `checkBotAuthorization()`: checks the bot authorization rules
- `checkUserAuthorization()`: checks the user authorization rules
- `handleRestartCommand()`: handle the restart command procedure, to reset the bot status
- `handleCommand()`: handle every request sent to the bot, managing the status




After completed the installation of the framework and setted the webhook, every bot request (for example, a message sent to the bot) will go firstly to the `hook.php` file. This file contains the autoloaders and this command:
```php
// inside file hook.php

$development_mode = "<SOME_MODE>";
Init::initRequestProcessing($development_mode);
```
<br>

The `Init` class (inside `init/` folder) is made of static methods and attributes. Its purpose is to have a better maintainability and a clearer breakdown of the steps for starting the processing of a bot's request.

Indeed, the content of the `initRequestProcessing($development_mode)` has the following method calls:
- `initializeConfiguration($development_mode)`: initialize the configuration, better explained in [[Configuration page|Configuration]]
- `initializeDatabase()`: initialize the database, through the configuration informations
- `initializeBotSdk()`: initialize the Telegram Bot SDK object, to read and send the bot's requests
- `initializeUser()`: initialize the User class, useful to manage the request state
- `checkBotAuthorization()`: checks the bot authorization rules
- `checkUserAuthorization()`: checks the user authorization rules
- `handleRestartCommand()`: handle the restart command procedure, to reset the bot state
- `handleCommand()`: handle every request sent to the bot, managing the state




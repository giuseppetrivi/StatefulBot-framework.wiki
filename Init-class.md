After completed the [[installation of the framework|Getting-started#%EF%B8%8F-installation]], every bot request (for example, a message sent to the bot) will initially go to the `hook.php` file. This file contains the autoloaders, to automatically load every file in the project, and the following method call:
```php
// inside file hook.php

$development_mode = "<SOME_MODE>";
Init::initRequestProcessing($development_mode);
```
<br>

The `Init` class, inside `init/` folder, is made of static methods and attributes. Its purpose is to have a better maintainability and a clearer breakdown of the steps for starting the processing of a bot's request. So it is not a class that respects the fundamental principles of OOP design, but it is only a container of static methods and attributes.

Indeed, the content of the `initRequestProcessing($development_mode)` has the following method calls:
- `initializeConfiguration($development_mode)`: initialize the configuration, better explained in [[Configuration page|Configuration]]
- `initializeDatabase()`: initializes the database through the configuration informations
- `initializeBotSdk()`: initializes the Telegram Bot SDK object instance to read and send the bot's requests (LINK)
- `initializeUser()`: initializes the User class, useful to manage the request state (LINK)
- `checkBotAuthorization()`: checks the bot authorization rules (rules, LINK)
- `checkUserAuthorization()`: checks the user authorization rules (rules, LINK)
- `handleRestartCommand()`: handles the restart command procedure, to forcing the reset of the bot state
- `handleCommand()`: handles every request sent to the bot, managing the state

<br>




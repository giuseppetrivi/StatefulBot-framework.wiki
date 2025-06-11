## 🛠️ Installation

The steps to get this framework ready and to start developing your Telegram Bot are:
- Download and install [PHP](https://www.php.net/) and [Composer](https://getcomposer.org/). You'll use Composer to eventually update packages.
- Clone this repository on your server (or locally) with the following command: 
```bash
git clone https://github.com/giuseppetrivi/StatefulBot-framework.git
```
- Create a Telegram Bot via [@BotFather](https://t.me/BotFather) ([here is a simple guide](https://deepakmohansingh.medium.com/how-to-build-a-telegram-bot-using-php-absolute-beginner-guide-f4262174442d)). 
- Set the webhook to the `hook.php` file and fill the `config.json` file with necessary information (like Telegram Bot API token).
<!-- 
- Before making the first changes, choose your Telegram Bot name and execute the following command (using Git Bash) to change the main namespace name (better explained in [[Chapter 3|Autoloaders]]), putting it in the place of `<HERE_YOUR_BOT_NAME>`:
```bash
cd /path/to/project/
find . -type f -not -path ".git" -exec sed -i 's/CustomBotName/<HERE_YOUR_BOT_NAME>/g' {} \;
``` 
-->
<br>

## 📚 Mention to packages used from this project

The Composer packages in this framework are the following:
- [`telegram-bot-sdk`](https://github.com/telegram-bot-sdk/telegram-bot-sdk): a PHP Telegram Bot SDK to handle the requests from/to Telegram Bot
- [`meekro`](https://github.com/SergeyTsalkov/meekrodb): a PHP library to easily interface with database and SQL queries
- [`phpunit`](https://docs.phpunit.de/en/11.5/): a PHP framework for writing tests and a command-line tool for running these tests

<br>

## 📝 Code style

The code style followed in the files of this project (except for the external library classes) is the following:

| TYPE                    | STYLE                  |
| ----------------------- | ---------------------- |
| class instance variable | `$_InstanceName`       |
| class definition        | `ClassName`            |
| attribute or variable   | `snake_case_var`       |
| method or function      | `camelCaseFun`         |
| constants               | `SNAKE_UPPERCASE_CONST`|

<br>

## 📐 Architecture

The architecture of the framework is shown in the following diagram and resembles an [MVC (Model-View-Controller)](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller). The three white squares are the three architectural main components: the controller (in the middle) calls the view (left) to show the "UI" and calls the entities of model (right) to use data from database, Telegram Bot API service and any other external service (low, outside the box). <br>
The `ConfigurationHandler` class is where the configuration properties are handled ([[Chapter 5|Configuration]]) and the `Init` class is the class where the request's processing starts ([[Chapter 4|Init class]]).

<img src="https://github.com/user-attachments/assets/fc18a89d-7471-40e1-b5bb-c0af9d92dfbd" width="80%">

<br><br>

## 🗂️ Folder structure and files

These are the main folders of the framework project:

- `config/` contains configuration files and a class to handle it
- `control/` contains classes that handles the logic of the state management of the bot
- `docs/` contains some useful documents about the project \[*not necessary*]
- `entities/` contains classes that communicate with external services (like APIs or a database), or classes that implements some specific objects
- `exceptions/` contains custom exceptions
- `init/` contains the `Init` class, where the request's processing starts
- `logs/` is a folder to store logs
- `vendor/` contains Composer's downloaded packages
- `view/` contains classes to handle the messages shown to the final user on the bot and everything about the "UI" of the bot (messages, emoticons, buttons, etc...)

You can read the folders `entities/`, `view/` and `control/processes/` respectively as the MVC folders.

<br>

Instead, these are the files in the main folder of the framework project:
- `hook.php` is the file to be set as Telegram Bot webhook and is the first file to be called for each bot's request
- `file_to_test_snippets.php` is a simple file to test the server or some specific functionality \[*not necessary*]
- `composer.json` and `composer.lock` contain the configurations of Composer packages
- `project_autoloader.php` is the autoloader file that sets up the autoloading rules using the class `Psr4AutoloaderClass`, which follows the [PSR-4 standard](https://www.php-fig.org/psr/psr-4/)

<br>


## 🛠️ Installation

The steps to get this framework ready and to start developing your Telegram Bot are:
- Download and install [PHP](https://www.php.net/) and [Composer](https://getcomposer.org/) (to update packages). You'll use Composer to eventually update packages.
- Clone this repository on your server (or locally) with command `git clone https://github.com/giuseppetrivi/telegram-bot-basic-project-structure.git`.
- Create a Telegram Bot via [@BotFather](https://t.me/BotFather) ([here is an simple guide](https://deepakmohansingh.medium.com/how-to-build-a-telegram-bot-using-php-absolute-beginner-guide-f4262174442d)). 
- Set the webhook to the `hook.php` file and fill the `config.json` file with necessary informations (like Telegram Bot API token).
<br>

The Composer packages into this framework are the following:
- [`telegram-bot-sdk`](https://github.com/telegram-bot-sdk/telegram-bot-sdk): a PHP Telegram Bot SDK to handle the requests from/to Telegram Bot
- [`meekro`](https://github.com/SergeyTsalkov/meekrodb): a PHP library to easily interface with Database and SQL queries

<br>

## 📝 Code style

The coding style followed in the files of this project (except for the external library classes) is the following:

| TYPE                    | STYLE                  |
| ----------------------- | ---------------------- |
| class instance variable | `$_InstanceName`       |
| class definition        | `ClassName`            |
| attribute or variable   | `snake_case_var`       |
| method or function      | `camelCaseFun`         |
| constants               | `SNAKE_UPPERCASE_CONST`|

<br>

## 📐 Architecture

The architecture of the framework is shown in the following diagram and reminds to an [MVC (Model-View-Controller)](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller):
![ConditioBot_class_diagram2](https://github.com/user-attachments/assets/9cb2a3af-ddf3-43ad-b889-c3d62518fa63)

The three white squares are the three architectural components. The controller calls the view to show the "UI" and calls the entities of model to use data from database, Telegram Bot API service and any other external service.

<br>

## 🗂️ Folder structure and files

These are the main folder of the framework:

- `config/` contains configuration files and class to handle it
- `control/` contains classes that handles the logic of the state management of the bot
- `docs/` contains some useful documents about the project
- `entities/` contains classes that communicate with external services (like APIs or a database), or classes that implements some specific objects
- `exceptions/` contains custom exceptions
- `init/` contains the `Init` class, where the request's processing starts
- `logs/` folder to store logs (need to be set by the server as a default class)
- `vendor/` contains Composer's downloaded packages
- `view/` contains classes to handle the messages shown to the final user on the bot and everything about the "UI" of the bot (messages, emoticons, buttons, etc...)

You can read the folders `entities/`, `view/` and `control/processes/` respectively as the MVC folders.

<br>

Instead, these are the files in the main folder of the framework project:
- `hook.php` is the file to be setted as Telegram Bot webhook and is the first file to be called for each bot's request
- `file_to_test_snippets.php` is a simple file to test the server or some specific functionality (can be removed)
- `composer.json` and `composer.lock` contains the configurations of Composer packages
- `project_autoloader.php` is the autoloader file that setup the autoloading rules using the class `Psr4AutoloaderClass` (which follows the [PSR-4 standard](https://www.php-fig.org/psr/psr-4/))

<br>


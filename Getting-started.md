## 🛠️ Installation

The pratical steps to get this framework ready and to start developing your Telegram Bots are:
- Download and install [PHP](https://www.php.net/) and [Composer](https://getcomposer.org/) (to update packages). You'll use Composer to eventually update packages.
- Clone this repository on your server (or locally) with command `git clone https://github.com/giuseppetrivi/telegram-bot-basic-project-structure.git`.
- Create a Telegram Bot via [@BotFather](https://t.me/BotFather) ([here is an simple guide]()). 
- Set the webhook to the `hook.php` file and put your Telegram Bot API Token into the `config.json` file.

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

<br>

## 🗂️ Folder structure

<br>


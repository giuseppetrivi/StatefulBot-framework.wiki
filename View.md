The `view/` folder handles all the strings for the response messages, the bot buttons logic and, in general, all the stuff about the visualization of responses during the interaction with the Telegram Bot (the UI, in a way).

The `MenuOptions` class is a class of constants only, which represents the bot's static commands. The constants should be the keys of the array `$valid_static_inputs` in each process class (this is better explained [[here]] (LINK)):
```php
// inside the MenuOptions class

  public const COMMAND_START = '/start';
  public const COMMAND_RESTART = '/restartbot';
```
```php
// inside a process class
  protected array $valid_static_inputs = [
    view\MenuOptions::COMMAND_START => "startProcedure",
    view\MenuOptions::COMMAND_RESTART => "restartProcedure"
  ];
```
<br>

The `ViewWrapper` class is similar to `BaseEntity` class, mentioned in the [[Chapter 7|Entities]]. This class has a defined `__callStatic` magic method which, for every "get" static call of the `Keyboards` and `InlineKeyboards` sub-classes, returns the formatted buttons to set as argument into `reply_markup` parameter, inside a `sendMessage` request, for example. <br>

The buttons can be defined statically as public constant into the sub-classes (is described inside the specific file of the classes how to do this). <br>
For `Keyboards` and `InlineKeyboards` are used, respectively, `KeyboardsTrait` and `InlineKeyboardsTrait`, two [traits](https://www.php.net/manual/en/language.oop5.traits.php#:~:text=Traits%20are%20a%20mechanism%20for,living%20in%20different%20class%20hierarchies.) which offers the functions to create the keyboard and the inline keyboard from an array:
```php
// inside Keyboards class

  public const MAIN_MENU = [
    [MenuOptions::COMMAND_START, MenuOptions::COMMAND_RESTART]
  ];
```
```php
// example of usage

$_Bot->sendMessage([
  'text' => "==> " . $test,
  'reply_markup' => Keyboards::getMainMenu()
]);
```

<br>
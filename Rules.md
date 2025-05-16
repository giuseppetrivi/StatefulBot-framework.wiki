When a Telegram user sends messages to the bot it might be useful to check some properties, for example if he is allowed access to the bot or his legal permit has expired. These are the **rules**. Into the `entities/authorization_rules/` folder there are the files which handle the rules. 
<br>

For each of these properties you can create a new class that extends the `Rule` base class (as, in the example, `CheckIfUserIsActiveRule` and `CheckIfUserIsSubscripedRule`) and define the `rule()` method, as in the example below:
```php
// for example, the bot can be used only from users directly activated from an Admin

class CheckIfUserIsActiveRule extends Rule {

  public function rule() {
    if ($this->getUser()->isActive()) {
      return true;
    }
    return false;
  }

}
```
Then you have to add the instances of the classes you've created into the `private function rulesToAdd()`, inside the `UserAuthorization` class:
```php
private function rulesToAdd() {
  $this->addRule( new CheckIfUserIsActiveRule($this->getUser()) );
  $this->addRule( new CheckIfUserIsSubscriptedRule($this->getUser()) );
}
```

The `UserAuthorization` class takes all the rules classes and with the method `verifyAuthorization()` will execute the `rule()` method of every instance you have added inside the `rulesToAdd()` method. So, you can verify all the necessary rules and also get specific error messages for each one, in case some of the rules doesn't pass the check. 

<br>

The basic rules inserted as example inside the starting project are invoked for every webhook request, as they are inside the `initRequestProcessing()` method (more info [[here|Init class]]). You can use the rules logic as you wish, to make request processing more robust.

<br>
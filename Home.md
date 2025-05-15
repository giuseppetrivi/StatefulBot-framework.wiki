🧩 **ConditioBot** is a PHP framework to easily create a Telegram Bot. This framework is **built specifically for [[state management|Home### Understanding the state management problem]]**.

Through this wiki you'll find out how to use it (link), some basic architectural aspects (link) and all the implementation specifications (link). <br>
You'll finally understand how to use the framework to easily create complex Telegram Bots.
<br>
<br>

### Understanding the state management problem

When you are dealing with Telegram Bot development, you notice that each bot request is stateless, so every request is new to the Telegram Bot webhook. If you want to create a complex procedure in your Telegram Bot, you need to handle it manually, checking that each request is in the right moment of procedure and responding accordingly, changing the state.

To give <u>a pratical example</u>, imagine you want to develop a Telegram Bot that asks you for your name, your nickname and your email address, in this specific order, one by one. 
Starting from a `/start` command, the bot sends you the message `Send your name`, so you send your name `Giuseppe`. When you send your name, the hook basically doesn't know that you are in this specific procedure, but it sees every command as equally new. So you need to keep the state of your procedure and checking it every time a message (or a request, in more general way) is sent to the bot, to check if the message sent is consistent with the specific state of the bot, and then updating the state.

Implementing this logic manually can be challenging, but with this framework does everything automatically. You only need to follow some basic rule I will explain later in this wiki (link!).



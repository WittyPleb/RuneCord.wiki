### .env.example

**This guide is updated for version 3.0.1**

###### `TOKEN`
To get the value for `TOKEN` you must first create an application on [Discord](https://discordapp.com/developers/docs/intro).

You may name the application whatever you wish, but whatever you name it, will be the name of your bot.

After your application is created, you have to click on the button 'Create a Bot User'. Then you will see a value for token, but it is hidden. Just click on 'click to reveal' and your token is right there. Copy the entire token and paste it in your `.env` file for the value of `TOKEN`.

###### `APP_ID`
To get your `APP_ID` you just simply copy the `Client/Application ID` for your application. **NOT YOUR BOTS ID**.

###### `ADMIN_ID`
To get your `ADMIN_ID` you can enter the official [Discord](https://discord.me/runecord) channel and type `~id` in the `#testing` channel. The value given is what you use for `ADMIN_ID` in your `.env`.

###### `TWITTER_API`
To get the value for your `TWITTER_API` in the `.env` you must go to [Twitter](https://twitter.com/) and create a widget by going to `Settings->Widget`. Set the username for the twitter widget to `JagexClock`, then click 'Create Widget'.

Once the widget is created, you will see a textbox area with some source code. You will see a long number named `data-widget-id` in the source code, you must select that number, and add it to your `.env`, that is the value for your `TWITTER_API`. If you fail to add this, the `~vos` command **will not** work.

###### `CARBON_KEY`
You will get this key when you add your bot to [Carbon](https://www.carbonitex.net/discord/).

###### `DISCORD_BOTS_KEY`
You will get this key when you add your bot to [Discord Bots](https://bots.discord.pw/).

**If you do not have a Carbon key, remove this value from your `.env` file.**  
**If you do not have a Discord Bots key, remove this value from your `.env` file.**
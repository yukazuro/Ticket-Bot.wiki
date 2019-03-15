There are two configuration files, explained below.
  
> The `config.json` file contains all the settings for the bot. Use it to customize it how you'd like.
> The `locale.json` file contains all messages and languages that the bot uses. You can use it to customize what the bot sends, or even translate it to a specific language.
  
This guide will explain how to customize both correctly.

## `config.json`
**`clientId`** `String`  
The client ID of your bot's application.

**`token`** `[String]`  
The token of the bot application that will be used to log into Discord. You can create or find one on the [developer portal](https://discordapp.com/developers).

**`prefix`** `[Array<["!"]>]`  
An array of one or more prefix(es) that the bot will respond to. By default, it is set as `!`, but it can be changed/more can be added. Regardless of what's added here, the bot will also reply to mentions, unless set not to (see below).

**`replyToMentions`** `[Boolean<true>]`  
Whether the bot should also reply to mentions as a prefix or not. Set to `true` by default.


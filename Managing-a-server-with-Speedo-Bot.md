# Managing a server with Speedo Bot
## Before you begin
First, make sure you are a moderator in your server and have invited Speedo Bot using the invite link from the [README.md file](https://github.com/JavascriptLearner815/speedo-bot/blob/master/README.md).

Also note that the `<reason>` argument is always mandatory if present in the usage, because every acceptable moderation action has a reasonable reason.
## Basic Actions
Speedo Bot supports a few basic actions you will need to manage a server on a basic level.
To clear a certain amount of messages in a channel, you use the `speedo prune` command. 
To use this command, you will need to supply a number from 1 to 99, which will be the amount of messages before this command's messages to 
delete in bulk.

**Note:** _Speedo Bot has the same restrictions as any other bot, so it can only delete messages in bulk that aren't older than 2 weeks.
If you want to clear all the messages in a channel, just right-click it and click "Clone Channel", then delete the old one._

To display basic server information, you would just use the `speedo server` command.

To review and approve a user's avatar URL, use the `speedo avatar` command followed by their @username.

If you don't mention someone by their @username, the bot will respond with your own avatar URL.
## Roles & Permissions
It's handy to have role & permission features in a bot. Let's review what this one has to offer about this.

You can give someone a role by using `speedo role <user> <role> <reason>`, `<user>` meaning the [User](https://discord.js.org/#/docs/main/stable/class/User) to find as a [GuildMember](https://discord.js.org/#/docs/main/stable/class/GuildMember) from the guild to give the role to, `<role>` meaning the
name of the role to give, and `<reason>` meaning the displayed reason, which will be shown by either DM or embed in the server.

To remove a role, use `speedo remove-role <user> <role> <reason>`. An embed will be sent and the bot will *try* to DM that user.

You can also check someone for a permission with `speedo has-permission <user> <permission>`.
`<permission>` must be a valid permission from the [discord.js documentation](https://discord.js.org/#/docs/main/stable/class/Permissions?scrollTo=s-FLAGS).
## Moderation Actions
These are the most important for bigger servers, as many people won't follow the rules.

To kick or ban a member, just use `speedo kick <user> <reason>` or `speedo ban <user> <reason>`, and super quickly, they'll be kicked or banned.

To unban, use `speedo unban <id> <reason>`. To get a user's ID, right-click them and then click "Copy ID".

**Note:** _Because Speedo Bot is my own bot, it won't ban or kick me. Just right-click me and click "Kick SpeedoThreeSixty" or "Ban SpeedoThreeSixty" if you have to. But why would you? 🤔_



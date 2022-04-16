## Discord Commands
These commands are commands that can be run through discord.

### Account Bot
These commands can be run on any text channel not blacklisted in the configs "server.account.channelBlacklist" list.

Any command in **bold** can only be run by admin discord users (have a role defined in the "server.account.adminRoles" list).

Require the "server.account.prefix" prefix text in order for the text typed to processed as a command. (e.g. "!help")
* help - Lists all of the account commands listed below. Does not show the admin commands if the discord user running it is not an admin.
* **linkuser @user <MINECRAFT_USERNAME>** - Links the pinged discord account to the given minecraft account. Fails if the user is already linked, or if there is no minecraft account with that name. (Or if the pinged discord account has left the server). If "server.account.autoWhitelist = true" then the given minecraft account will also be whitelisted.
* **unlinkplayer <MINECRAFT_USERNAME>** - Unlinks the given minecraft account from whichever discord account happens to be linked to it.
* **discordlist** - Lists data about every linked minecraft/discord account. **WARNING: Sensitive data, do not run in a public channel!**
* link - Starts the linking process for the user who ran the command. Sends them a "link key" to their DM's so that they can then run the /discordlink command in-game to link their discord and minecraft accounts.
* unlink - Unlinks the user who ran the command. Will undo partial links as well, for users who ran the link command but didn't finish the link in-game.

### Chat Bot
This command can only be run in the text channel defined in "server.chat.channel".
* /list - Lists all players that are currently online at the time this command was run.

### Console Bot
The console bot will interpret any minecraft command that can be run in a server console context typed in the text channel defined in "server.console.channel", and requires the prefix defined in "server.console.prefix".

### Currency Bot (Requires Lightman's Currency)
These commands can only be run in the text channel defined in Lightmans Currency's "server.discord.channel" config.

Require Lightmans Currency's "server.discord.prefix" prefix text in order for the text typed to processed as a command. (e.g. "!help")
* help - Lists all of the currency bot commands listed below.
* notifications <help|enable|disable> - enable or disable input will enable or disable trade notifications for the user running the command. Note, that even with notifications enabled, they cannot receive trade notifications without first linking their account with the !link or !linkuser commands.
* search <sales|purchases|barters|all> [searchText] - Searches all Trading Servers (traders that are listed in the Trading Terminal), and lists all trades that meet the search criteria (searchText can be omitted, but if given it will filter out trades by their sell/purchase item(s)). Running "!search all" will list all trades.
* search <players|shops> [searchText] - Searches all Trading Servers (traders that are listed in the Trading Terminal), and list all traders and their trades that meet the search criteria (searchText can be omitted, but if given it will filter out trades by their owner name <players> or the trader name <shops>). Running "!search players" or "!search shops" will list all traders and their trades (I personally think this sorting method of search results looks much nicer).

## Minecraft Commands
These commands are commands that must be run in Minecraft itself. Any command flagged as **Player Only** can only be run by a player, otherwise they should be able to be run by the server console.

* /linkdiscord <linkkey> - **Player Only** The second step of the account linking process. Used to link the players minecraft account via the link key given to them in a DM after they ran the !link command with their discord account.
* /discordlist - The minecraft equivalent of the !discordlist command. Lists data of every linked account. Can only be run by admins.
* /unlinkdiscord - **Player Only** The minecraft equivalent of !unlink. Unlinks the player who ran the command from their discord account.
* /unlinkdiscordadmin <playerName> - The minecraft equivalent of !unlinkplayer <MINECRAFT_USERNAME>. Unlinks the given minecraft player from their discord account (they do not need to be online, but as a side-effect, it will not auto-fill player names if they are online).
* /reloadmessages - Reloads the messages from the "lightmansdiscord_messages.txt" file.
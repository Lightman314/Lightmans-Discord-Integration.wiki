## Setup Guide
### Notes
Lightman's Discord Integration is a server only mod, and while it can be installed on a client it will not do anything (even for single-player worlds that are published to LAN, etc.). Lightman's Discord should be compatible with most if not all other mods as it merely listens to events and runs commands in the most vanilla method I could find.

## Step 1: Creating the Discord Bot on Discord
First you'll need to create your discord bot on discords developer portal. There are many other tutorials for this, but I'll do my best to guide you through the process.
* Log in to discord on your browser and go to [https://discord.com/developers/applications](https://discord.com/developers/applications).
* If you don't already have an application, click on the create applications button in the top-right corner. You can name your application whatever you like as this isn't the actual bot, merely it's holder of sorts. I still recommend you name it something legible though, as you may need to come back here later.
* On your new application go to the "Bot" tab and click the "Add Bot" button. This will create the bot through which the mod will be interacting with your discord server.
* Note: Once you create the bot, it will give you a bot token. It will only give you this once, so save it in a text document somewhere secure, as **anyone** can use this bot token to have your bot do stuff.

## Step 2: Setting up the bots permissions
* First and most important, due to how the bot will need a permanently available list of discord server members at all times to run commands for linked accounts, you **ABSOLUTELY MUST** turn on the **Presence Intent**, **Server Members Intent**, and **Message Content Intent** options that can be found on the bot tab. Failing to do so will cause an error when the JDA boots up.
![](https://i.imgur.com/QG151Wd.png)
* Now that that's taken care of you can add the bot to your server via the OAuth2 tab of your discord application. Go to the bottom to the OAuth2 URL Generator, and select the "bot" scope. Then below select the permissions you wish to give the bot. (At this point I don't have an exhaustive list of what permissions are required, so if you feel safe just select "Administrator" to give the bot admin privileges. This mod is open-source, I promise I didn't hide anything sus in there :P)
* Once you've generated the URL with the right permissions, just copy/paste that url into a new tab in your browser and you can select which server to add the bot to. Once you've added it to your discord server, you should be good to go.

## Step 3: Setting up the Minecraft config
* Lightman's Discord Integration uses forge's config system to generate & read the config file, so you will need to launch the server at least once with this mod installed in order to generate a blank config file.
* Once the config file has been generated it can be found in _world_/serverconfig/lightmansdiscord-server.toml
* The first and most important input you need to define for the config is the `token` input. This is where you put the token of the bot you created in steps 1 & 2, which can be found on the Bot tab of your application right underneath it's username. Simply copy that token and replace the <EMPTY> text with your bots token.

### Setting up the Server Chat channel
The server chat channel is fairly easy to set up, you simply need to copy the channel id of the text channel you wish to work as the server chat into the `server.chat.channel` config input. You can get the channel's id by right-clicking on it and clicking the "Copy ID" option that appears if you are in development mode (Can be enabled in APP SETTINGS -> Advanced on discord). You can also customize the formatting in which discord messages appear in Minecraft and vice versa within the `lightmansdiscord_messages.txt` file that will appear in your servers config folder.

### Setting up the Server Console
**IMPORTANT NOTE**

The server console channel, is for admin use only, and thus you should only assign a secure/private text channel to the console channel.
The console channel allows *anyone* with access to it to run any admin command they so desire on the server.

The server console is likewise fairly easy to set up, you simply copy the channel id of the text channel you wish to be able to run console commands on. Note that the console channel will only give console output for commands run through it, and will not give a full console output. Also note that no user checks are run before running the command, so ensure that only users you want to be able to run commands can send messages in that channel. You can also define the command prefix (default "/") should there be interference with other bots. You can change the prefix to empty to run all messages input as commands, although this will prevent users from having discussions in this channel.

### Setting up the Account Linking
Account linking is enabled automatically, and the commands can be run on any text channel on the discord server by default, however you can blacklist certain channels by adding their channel id to the `server.account.channelBlacklist`. You can also give account linking admin abilities to users with certain roles by putting their role id's into the `adminRoles` config option. Only users with the admin role can run the `linkuser` & `unlinkplayer` command. The other config options for the account linking should be fairly self-explanatory as well, and you can get a list of commands by running the `help` command.

### Setting up the Bot's Activity
While the server is up, the bot can customize its displayed activity to show how many players are online, or other such information. The type of activity and the activity text can be customized within the `lightmansdiscord_messages.txt` file in your config folder, and activity modification can be disabled by setting the `activityType` to DISABLED should you be changing the bots activity elsewhere, or simply not wish to use the feature.

### Customizing the Bot's Messages
You can customize most messages sent by the bot by editing entries in the `lightmansdiscord_messages.txt` file that will be generated in your config folder (not the serverconfig folder). Nearly all messages sent, can be customized in some manner, however not all were able to be included due to technical limits (such as search results from the currency search command, etc.).
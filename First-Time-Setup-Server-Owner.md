## Getting Started
Installing TerrariaChatRelay (or TCR for short) starts with installing the required mods and starting up your server. Only the server is required to download and install this mod. If you try to run the mod on tModLoader from in-game using Terraria.exe, it will automatically be disabled.

**This mod will only run from a server console. 
<br />tModLoader users must use start-tModLoaderServer.bat. This should be located in your Terraria folder.**

Both TShock and tModLoader are not required together. Please choose only one of the two below.

### tModLoader
* Download [TerrariaChatRelay Mod](https://github.com/xNarnia/TCR-TerrariaChatRelay/releases)
* Alternatively, download the mod from the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2669581349)

### TShock
* Download [TerrariaChatRelay-TShock Plugin](https://github.com/xNarnia/TCR-TerrariaChatRelay/releases)
* Unzip the .ZIP file 
* Place the contents in **TShock Folder/ServerPlugins**

## Configuration File
TerrariaChatRelay can be configured using ModConfig for TModLoader. You can find the config in the Mod List menu.

When you initialize your server, a new folder with new configuration files called **TCR.json** and **TerrariaChatRelay-Discord.json** will be generated. In here, you will find useful flags for enabling and disabling different features, as well as entire relays.

The TerrariaChatRelay.json file is located in your **Mod Configs folder**, usually found in your Documents/My Games/Terraria/TModLoader folder.

Below is a sample of the default configuration.

### TCR.json
The default configuration that has flags for all relays.
```json
{
  "ShowChatMessages": true,
  "ShowGameEvents": true,
  "ShowServerStartMessage": true,
  "ShowServerStopMessage": true,
  "CheckForLatestVersion": true
}
```

### TerrariaChatRelay-Discord.json
The default configuration for the Discord to Terraria relay.
<br />For more information on how to get a BOT token, visit the [Discord Relay Setup](Discord-Relay-Setup) page.
```json
{
  "CommentGuide": "Setup Guide: https://tinyurl.com/TCR-Setup",
  "EnableDiscord": true,
  "CommandPrefix": "t!",
  "ShowPoweredByMessageOnStartup": true,
  "OwnerUserId": 0,
  "ManagerUserIds": [
    0
  ],
  "AdminUserIds": [
    0
  ],
  "HelpEndpoint1": "Use commands to handle denying sending and receiving! Use 't!help admin' for more information",
  "EndPoints": [
    {
      "BotToken": "BOT_TOKEN",
      "Channel_IDs": [],
      "Console_Channel_IDs": [],
      "DenySendingMessagesToGame": [],
      "DenyReceivingMessagesFromGame": []
    }
  ],
  "HelpGameStatus1": "Sets the bots now playing status. Can be configured with variables",
  "HelpGameStatus2": "%playercount% = Number of current players on the server",
  "HelpGameStatus3": "%maxplayers% = Maximum number of players allowed, based on serverconfig.txt or command prompt entry",
  "BotGameStatus": "with %playercount%/%maxplayers% players!",
  "BotChannelDescription": "%worldname% - **Players Online:** %playercount% / %maxplayers%",
  "RetryHelp": "Set NumberOfTimesToRetryConnectionAfterError to -1 to retry infinitely",
  "NumberOfTimesToRetryConnectionAfterError": 5,
  "SecondsToWaitBeforeRetryingAgain": 10,
  "HelpFormat1": "You can insert any of these formatters to change how your message looks! (CASE SENSITIVE)",
  "HelpFormat2": "%playername% = Player Name",
  "HelpFormat3": "%worldname% = World Name",
  "HelpFormat4": "%message% = Initial message content",
  "HelpFormat5": "%bossname% = Name of boss being summoned (only for VanillaBossSpawned)",
  "HelpFormat6": "%groupprefix% = Group prefix",
  "HelpFormat7": "%groupsuffix% = Group suffix",
  "EmbedPlayerMessages": false,
  "EnableSlashCommands": true,
  "TerrariaInGameDiscordPrefix": "[c/7489d8:Discord] - ",
  "PlayerChatFormat": "> **%playername%:** %message%",
  "PlayerLoggedInFormat": ":small_blue_diamond: **%playername%** joined the server.",
  "PlayerLoggedOutFormat": ":small_orange_diamond: **%playername%** left the server.",
  "WorldEventFormat": "**%message%**",
  "ServerStartingFormat": ":small_blue_diamond: **%message%**",
  "ServerStoppingFormat": ":small_orange_diamond: **%message%**",
  "VanillaBossSpawned": ":anger: **%bossname% has awoken!**",
  "HelpRegex1": "For more advanced users, you can use RegexMessageReplace to modify/filter the final message being sent.",
  "HelpRegex2": "Example (Filtering nth mob kill annoucements): { \"^.+ has defeated the \\d+th .+$\": \"\" }",
  "RegexMessageEnabled": false,
  "RegexMessageReplace": {
    "^(.*)$": "$1"
  },
  "HelpHideMessageWithString": "If the raw message has any of the strings in this list, it will not relay the message.",
  "HideMessagesWithString": []
}
```

If you want to setup multiple channels, your channel ID's would look like this
```json
      "Channel_IDs": [
        11111111111,
        22222222222,
        33333333333
      ]
```

You will be required to make changes to the config in order to begin using the TerrariaChatRelay. Configure the flags appropriately, then restart your server. Your changes will take effect upon reloading then you're done!

# FAQ
### Websocket connection was closed!
You might have `Message Content Intent` disabled in your Developer Portal. You need to enable it for the bot to see your Discord messages.

### Problems persist? Join the Discord!
You can [join our Discord](https://discord.com/invite/xAQGT4VetN) for more help.
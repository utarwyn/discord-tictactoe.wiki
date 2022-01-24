## Description

V3 is the new major release of the discord-tictactoe module!\
It brings support for **new discord.js release** and add support for **Discord buttons**.

#### This version uses:
| Discord.js | v13+   |
| ---------- | ------ |
| Node.js    | v16.6+ |

## Migration guide from v2

### Breaking changes

TODO

#### Configuration matching table from v2 to v3

| Module versionning | Slash command | Text command | Slash command option name |
| ------------------ | ------------- | ------------ | ------------------------- |
| v3.x.x             | command       | textCommand  | commandOptionName         |
| v2.2.x             | slashCommand  | command      | slashCommandOptionName    |

## Slash commands

This version uses a slash command by default named `tictactoe`. You can change it by updating config value `command` to what you need.\
You can check [config.example.json](https://github.com/utarwyn/discord-tictactoe/blob/next/config/config.example.json) file if you want to see a configuration preview.

Start the bot and you are ready to go! But, why the slash command is not available yet?\
You **must register it manually into your guild**. Find [more info here to know why](https://github.com/utarwyn/discord-tictactoe/issues/56#issuecomment-975412438).

Use one of these commands to deploy or delete the slash command:
| Command     | Description                                         | Needed rights       |
| ----------- | --------------------------------------------------- | ------------------- |
| ?tttdeploy  | Register slash command based on name you configured | Guild administrator |
| ?tttdelete  | Delete registered slash command                     | Guild administrator |

> ℹ️ **You want to use the legacy text command in parallel?**\
> Fill the value of configuration key `textCommand` to what you need and it will be enabled.

## Discord buttons

This version also uses Discord buttons by default.
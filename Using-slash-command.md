Starting from **version 2.2.0**, support for Discord slash commands has been added to the module! :+1:\
Check more info about them in the following blog post: https://blog.discord.com/slash-commands-are-here-8db0a385d9e6

Module supports two options for handling slash command, choose the one you prefer!

## 1. Using internal command (v2.2+)

First you **must set** the value of configuration `slashCommand` with the name you want for the command, for example `tictactoe`.

![Slash command final result](https://i.imgur.com/ZKT0tgr.png)

Start the bot and you are ready to go! But, why the slash command is not available yet?\
You **must register it manually into your guild**. Find [more info here to know why](https://github.com/utarwyn/discord-tictactoe/issues/56#issuecomment-975412438).

Use one of these commands to deploy or delete the slash command:
| Command     | Description                                         | Needed rights       |
| ----------- | --------------------------------------------------- | ------------------- |
| ?tttdeploy  | Register slash command based on name you configured | Guild administrator |
| ?tttdelete  | Delete registered slash command                     | Guild administrator |

> ℹ️ **You do not want to use the legacy text command in parallel?**\
> Leave the value of configuration key `command` to an empty text and it will be disabled.

## 2. Using it with a custom handler


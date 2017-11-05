# How to use the Bot's API ?

***

### Requirements

* Node.JS minimum **v6.10.2** *(can works before but I haven't tested yet)*
* A real text editor (please don't use the Windows Notepad 😜)
* And I think that's all!

***

### Getting started

> Don't forget to type **npm install** in the project directory.

**First of all**, import the main Bot class in your Node.JS script.
```Javascript
const TicTacToe = require("./tictactoe/Game.js");
```

And you just have to create the Bot like this:
```JavaScript
new TicTacToe({
    api_token: "YOU DISCORD'S BOT API TOKEN HERE",
    channel: "CHANNEL OF BOT"
});
```

### Need more options?
If you want, you have another options that you can pass in this options object :

| Option  | Description | Default value |
| ------------- | ------------- | ------------- |
| `api_token` | **REQUIRED** Your Discord's Bot API token | *-* |
| `channel` | **REQUIRED** The Bot channel | *-* |
| `command` | Command to start a game with another (users have to use **"!"** before the command) | `duel` |
| `auto_clear` | If you want to clear the channel between two games | `false` |
| `randomize_players` | If you want to randomize players before the game | `true` |
| `inactivity_cooldown` | Inactivity cooldown before the game restarts (in seconds) | `600` |
| `messages` | An object to customize messages of the Bot | **see below** |

### Custom messages?

| Key | Description | Default message |
| ------------- | ------------- | ------------- |
| `welcome` | To welcome everybody | Welcome on Tic-Tac-Toe Discord's game ! |
| `waiting_opponent` | When a player type the duel command | %player% is ready for a duel! |
| `begin_game` | When a game have just begun | %player1% and %player2% have just begun a game! |
| `introduce_round` | To introduce a new round | It's %player%'s turn (%symbol%) ! |
| `end_equality` | When nobody win the game | No winner! So sad! ☹️ |
| `end_victory` | When a player win a game! | %player% win the game! GG! 😉 |

### An AWESOME example
```JavaScript
const TicTacToe = require("./tictactoe/Game.js");

new TicTacToe({
    api_token: "MY API TOKEN",
    channel: "tictactoe",

    command: "tictactoe",
    auto_clear: true,

    messages: {
        welcome: "Welcome on my awesome Tic-Tac-Toe game !",
        end_victory: "OMG %player% won the game! :wink:"
    }
});
```

### And how to use a custom Discord Client ?

It's possible!
You must set the hidden option `use_custom_bot` to **true** and call the method **bindToClient** on your tictactoe object with your Discord client object. After, you can remove the `api_token` option. An example:
```JavaScript
const Discord = require("discord.js");
const TicTacToe = require("./tictactoe/Game.js");

const bot = new Discord.Client();

let tictactoe = new TicTacToe({
    channel: "tictactoe",
    use_custom_bot: true
});

tictactoe.bindToClient(bot);
bot.login("YOUR API TOKEN HERE");
```
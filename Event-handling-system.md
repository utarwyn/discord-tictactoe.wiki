Are you using custom dependencies to manage an economy, a leaderboard?\
You can link the TicTacToe module to whatever your want thanks to custom events!

## Event list

* [Win](#event-win)
* [Tie](#event-tie)

## How the event handling system works?

Connect the TicTacToe bot:
```js
const TicTacToe = require('discord-tictactoe');
const bot = new TicTacToe({
  token: 'YOUR_BOT_USER_TOKEN',
  language: 'en',
  command: '!ttt'
}); 
bot.connect().catch(() => console.error("Cannot connect TicTacToe bot"));
```

Usage:
```js
bot.on('EVENT', data => {
  // "EVENT" is the name of the event
  // "data" is the object with event data
});
```

## List of events

### Event `win`

Triggered when a guild member wins a game.

Example of data object:
```json
{
  "winner": {
    "id": "123456789123456",
    "displayName": "Maxime — Utarwyn"
  },
  "loser": {
    "id": "AI",
    "displayName": "the AI",
  }
}
```

Example of code usage:
```js
bot.on('win', data => {
  console.log(data.winner + ' wins the TicTacToe game!');
  console.log(data.loser + ' loses the TicTacToe game!');
});
```

### Event `tie`

Triggered when two players make a draw.

Example of data object:
```json
{
  "players": [
    {
      "id": "AI",
      "displayName": "the AI"
    },
    {
      "id": "123456789123456",
      "displayName": "Maxime — Utarwyn"
    }
  ]
}
```

Example of code usage:
```js
bot.on('tie', data => {
  console.log(data.players[0] + ' and ' + data.players[1] + ' made a draw!');
});
```

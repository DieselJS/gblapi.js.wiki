## Information
All of these will require you to have the Glenn Bot List NPM package installed! Here's How:
* Install the package: `npm i gblapi.js`
* Define it in your code: `const GBL = require('gblapi.js');`

You will also need a token to use these in your code! Here's how to get one:
* Run `g!token generate @bot` in the discord server
* Run `g!token show` to have the bot DM you the token!

## Posting Server Count
The `updateStats` function has two arguments: the server count, and the shard count. To not include a shard count, you can just supply `0` as the second argument.

```js
const GBL = require('gblapi.js'); // Require the package
const Glenn = new GBL('client id', 'your token');

const Discord = require('discord.js');
const client = new Discord.Client();

Glenn.updateStats(server_count, shard_count);
```

## Get Bot Statistics
```js
const GBL = require('gblapi.js'); // Require the package
const Glenn = new GBL('client id', 'your token');

const Discord = require('discord.js');
const client = new Discord.Client();

Glenn.getBot().then((data) => console.log(data)); // Get bot stats on the ID we provided in the constructor
```

## Get user profile
```js
const GBL = require('gblapi.js'); // Require the package
const Glenn = new GBL('client id', 'your token');

const Discord = require('discord.js');
const client = new Discord.Client();

Glenn.getBot('414713250832449536').then((data) => console.log(data));
```

## Has Voted?
```js
const GBL = require('gblapi.js') // Require the package
const Glenn = new GBL('client id', 'your token');

Glenn.hasVoted(message.author.id).then((voted) => {
  if(voted) {
    console.log("User has voted!")
  }
});
```
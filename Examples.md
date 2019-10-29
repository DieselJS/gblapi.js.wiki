## Information
All of these will require you to have the Glenn Bot List NPM package installed! Here's How:
1. Install the package: `npm i gblapi.js`
2. Define it in code using `const GBL = require('gblapi.js');`!

## Posting Server Count
```js
const GBL = require('gblapi.js'); // Require the package
const Glenn = new GBL('635573507056730142', 'XA-a2ee0f0215204efaaa987bda2c16e4ae');

const Discord = require('discord.js');
const client = new Discord.Client();

Glenn.updateStats(client.guilds.size, 0);
```

## Get bot stats
```js
const GBL = require('gblapi.js'); // Require the package
const Glenn = new GBL('635573507056730142', 'XA-a2ee0f0215204efaaa987bda2c16e4ae');

const Discord = require('discord.js');
const client = new Discord.Client();

Glenn.getBot().then((data) => console.log(data)); // Get bot stats on the ID we provided in the constructor
```

## Get user profile
```js
const GBL = require('gblapi.js'); // Require the package
const Glenn = new GBL('635573507056730142', 'XA-a2ee0f0215204efaaa987bda2c16e4ae');

const Discord = require('discord.js');
const client = new Discord.Client();

Glenn.getBot('414713250832449536').then((data) => console.log(data));
```

## Has Voted?
```js
const GBL = require('gblapi.js') // Require the package
const Glenn = new GBL("client id", "token")

Glenn.hasVoted(message.author.id).then((voted) => {
  if(voted) {
    console.log("User has voted!")
  }
});
```
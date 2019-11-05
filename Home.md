# Welcome to the Glenn Bot List Wiki!

#### Here is some basic documentation on our API wrapper:

We are going to be going over installation, tokens, fetching bot/user-profiles and posting server counts to Glenn Bot List's API.

## Using the API
## Information
All of these will require you to have the Glenn Bot List NPM package installed! Here's How:
* Install the package: `npm i gblapi.js`
* Define it in your code: `const GBL = require('gblapi.js');`

You will also need a token to use these in your code! Here's how to get one:
* Run `g!token generate @bot` in the discord server
* Run `g!token show @bot` to have the bot DM you the token!

## Posting Server Count
The `updateStats` function has two arguments: the server count, and the shard count. You do not need to specify a shard count. It defaults to 0.

```js
const GBL = require('gblapi.js'); // Require the package
const Glenn = new GBL('client id', 'your token');

const Discord = require('discord.js');
const client = new Discord.Client();

Glenn.updateStats(server_count, shard_count);
```

## Get Bot Statistics
Getting bot statistics on your bot can be important for learning about how it does on GBL! Using this command can get you some vote statistics, and other important information. Here is what it supplies:
* `id`: Bot client ID
* `name`: Bot name
* `owner`: Bot owner user ID
* `owners`: Other bot owners (array w/IDs)
* `library`: The bot code library (discord.js, discord.py, etc.)
* `monthly_upvotes`: Upvote count (in the current month)
* `all_time_upvotes`: Total upvotes (all time)
* `website`: Bot website or `None`
* `github`: Bot Github link or `None`
* `short_desc`: Bot short description
* `support_server`: Support server link
* `prefix`: Bot prefix
* `verified`: Bot is verified? `true/false`
* `trusted`: Bot is trusted? `true/false`
* `vanity_url`: Bot vanity URL
* `featured`: Bot is featured? `true/false`
* `invite`: Bot invite
* `server_count`: Bot server count
* `shard_count`: Bot shard count
* `tags`: Website tags (array)
* `votes`: All current bot votes (voted within 12 hours): `[{"timestamp":vote_timestamp,"id":"vote_user_id"}]`
* `rates`: All bot ratings: `[{"rate":1-5,"id":"rate_user_id"}]`

```js
const GBL = require('gblapi.js'); // Require the package
const Glenn = new GBL('client id', 'your token');

const Discord = require('discord.js');
const client = new Discord.Client();

Glenn.getBot().then((data) => console.log(data)); // Get bot stats on your bot, and log them to the console!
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
  if (voted) {
    console.log("User has voted!");
  }
});
```

## So let's get started!

* [Installation](https://github.com/DieselGaming/gblapi.js/wiki/installation)
* [Tokens](https://github.com/DieselGaming/gblapi.js/wiki/getting-a-bot-token)
* [Examples](https://github.com/DieselGaming/gblapi.js/wiki/examples)
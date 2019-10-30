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
Getting bot statistics on your bot can be important for learning about how it does on GBL! Using this command can get you some vote statistics, and other important information. Here is what it supplies:
* `id`: Bot Client ID
* `name`: Bot Name
* `owner`: Bot Owner User ID
* `owners`: Other Bot Owners (Array w/ids)
* `library`: The Bot Code Library (discord.js, discord.py, etc.)
* `monthly_upvotes`: Upvote Count (in the current month)
* `all_time_upvotes`: Total Upvotes (all time)
* `website`: Bot Website
* `github`: Bot Github Link or `None`
* `short_desc`: Bot Short Description
* `support_server`: Support Server Link
* `prefix`: Bot Prefix
* `verified`: Bot Is Verified? `true/false`
* `trusted`: Bot Is Trusted? `true/false`
* `vanity_url`: Bot Vanity URL
* `featured`: Bot is featured? `true/false`
* `invite`: Bot Invite
* `server_count`: Bot Server Count
* `shard_count`: Bot Shard Count
* `tags`: Website Tags (array)
* `votes`: All bot votes: `[{"timestamp":vote_timestamp,"id":"vote_user_id"}]`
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
  if(voted) {
    console.log("User has voted!")
  }
});
```
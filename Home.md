# Welcome to the Glenn Bot List Wiki!

#### Here is some basic documentation on our API wrapper:

We are going to be going over installation, tokens, fetching bot/user-profiles and posting server counts to Glenn Bot List's API.

## Using the API
All of these will require you to have the Glenn Bot List NPM package installed! Here's How:
* Install the package: `npm i gblapi.js`
* Define it in your code: `const GBL = require('gblapi.js');`

You will also need a token to use these in your code! Here's how to get one:
* Run `g!token generate @bot` in the discord server
* Run `g!token show @bot` to have the bot DM you the token!

## Posting Server Count
The `updateStats` function has two arguments: the server count, and the shard count. You do not need to specify a shard count. It defaults to 0.

#### On Start
```js
const GBL = require('gblapi.js'); // Require the package
const Glenn = new GBL('client id', 'your token', false);

const Discord = require('discord.js');
const client = new Discord.Client();

Glenn.updateStats(server_count, shard_count);
```

#### Every 15 Minutes
```js
const Discord = require('discord.js');
const bot = new Discord.Client();

const GBL = require('gblapi.js');
const Glenn = new GBL('client id', 'your token', false); // Bot ID and GBL Token

setInterval(() => {
    Glenn.updateStats(bot.guilds.size);
}, 15 * 60000) // Sends stats every 15 minutes
```
## Vote Webhook
If you would like to use a webhook to get notified when someone votes, you can use our webhook!

#### Creating A Webhook:
```js
const Glenn = new GBL('client id', 'your token', false, {webhookPort: 3001, webhookPath: "/GBLWebhook", webhookAuth: "Really Secure Password"}); // Use our bot's user id and GBL Auth Token
```

#### Using The Webhook:
```js
Glenn.webhook.on("vote", vote => console.log(vote)) // Will send you the user that voted when the vote is recived.
Glenn.webhook.on("ready", console.log) // Will console log when the webhook is online and ready to use!
```

## Check Votes
If you are sending users to our bot list to vote for your bot, and want to make sure they voted to use a certain feature, then this is how you can use our API to do so! In the code below, the `voted` variable will return `true/false`, based on if the user has voted for your bot.

```js
const GBL = require('gblapi.js') // Require the package
const Glenn = new GBL('client id', 'your token', false);

Glenn.hasVoted(message.author.id).then((voted) => {
  if (voted) {
    console.log("User has voted!");
  }
});
```

## Get Bot Statistics
Getting bot statistics on your bot can be important for learning about how it does on GBL! Using this command can get you some vote statistics, and other important information. Here is what it supplies:
* `id`: Bot client ID
* `name`: Bot name
* `main_owner`: Bot owner user ID
* `owners`: Other bot owners (array w/IDs)
* `library`: The bot code library (discord.js, discord.py, etc.)
* `monthly_upvotes`: Upvote count (in the current month)
* `all_time_upvotes`: Total upvotes (all time)
* `website`: Bot website or `""`
* `github`: Bot Github link or `""`
* `short_description`: Bot short description
* `support_server`: Support server link
* `prefix`: Bot prefix
* `certified`: Bot is certified? `true/false`
* `partnered`: Bot is partnered? `true/false`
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
const Glenn = new GBL('client id', 'your token', false);

const Discord = require('discord.js');
const client = new Discord.Client();

Glenn.getBot().then((data) => console.log(data)); // Get bot stats on your bot, and log them to the console!
```

## Get user profile
This may not be the most important feature of our API, but it can be useful to learn more about your users or get their profiles on Glenn Bot List. In the example below, the data variable will include all of the user data in a JSON structure.

```js
const GBL = require('gblapi.js'); // Require the package
const Glenn = new GBL('client id', 'your token', false);

const Discord = require('discord.js');
const client = new Discord.Client();

Glenn.getBot('414713250832449536').then((data) => console.log(data));
```
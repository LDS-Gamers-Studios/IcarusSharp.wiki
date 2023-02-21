Hello! If you're here, you may be interested in contributing to the development of Icarus, the LDSG Discord Bot.

This guide aims to provide you with the knowledge required to get started.  

_**If you're going to begin building a feature or helping with an issue on Icarus, please first contact GuyInGrey#4066 on Discord prior to starting to confirm it will be accepted.**_

## Tech Stack
* C# 10 via .NET 6 (Main Language)
* DSharpPlus 4.3.0 (Discord)
* EFCore 6.0.10 (C# -> DB)
* MySQL 8.0.32 (DB)
* ASP.net Blazor (Website)

## Prerequisites
* A basic understanding of C# development. Note that if you come from a Node.js/discord.js background, this will be easy to pick up.
* A basic understanding of Discord bots.
* A basic understanding of git; Branches, Commits, Pull Requests, Merging, and Issues.
* An IDE. [Visual Studio 2022](https://visualstudio.microsoft.com/vs/) is recommended (This is the only IDE GuyInGrey is familiar with), but Visual Studio Code should also be compatible. Both are free.
* A [MySQL 8](https://dev.mysql.com/downloads/mysql/) server. To match perfect compatibility, 8.0.32 is recommended.

## Repository Workflow
Within the repository, the `production` branch is the branch that reflects what is currently deployed in production and running on LDSG.  
Anything that's ready to be deployed will exist on the `master` branch.  
Any active development will exist on branches from `master`, such as `feature-foobar` or `buxfix-xyz`.  
When you want to work on a new issue, you'll create the related git flow branch based on `master`, push to your new branch as you work, then create a PR back into the `master` branch which will be reviewed.

## Setup (Est. 10-15 minutes after needed installations)
1. Create your Discord Bot account ([https://discord.com/developers/applications](https://discord.com/developers/applications))
    * The bot must have all privileged gateway intents enabled.
    * Take note of the client id and token.
2. Create your test server (or use the main one - contact GuyInGrey)
    * Invite your bot using this url (replacing CLIENTIDHERE with your bot's client id): https://discord.com/oauth2/authorize?client_id=CLIENTIDHERE&scope=bot%20applications.commands&permissions=549755678679
3. Clone the repository. The branch you clone depends on what you're doing.
4. Copy `/Icarus/config-example.json` as `/Icarus/config.json`
5. Fill in `config.json` will the needed values.
    * `discord`
        * `token` - Your bot token provided from 
        * `guild` - Your test server id
        * `webhook` - The webhook URL the bot will use for errors. Keep the webhook channel private as it may leak tokens, webhook urls, config values, or other unknowns, at this time
    * `sql`
        * `host`/`port`/`username`/`password`/`database` - Basic MySQL connection information for the server you setup
6. Open the project in your IDE by loading `/Icarus.sln`.
7. Congratulations! You should be fully setup and ready to begin development.
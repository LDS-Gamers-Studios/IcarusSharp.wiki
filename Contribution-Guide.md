Hello! If you're here, you may be interested in contributing to the development of Icarus, the LDSG Discord Bot.

This guide aims to provide you with the knowledge required to get started.  

_**If you're going to begin building a feature or helping with an issue on Icarus, please first contact GuyInGrey#4066 on Discord prior to starting to confirm it will be accepted.**_

## Tech Stack
* C# 10 via .NET 6 (Main Language)
* DSharpPlus 4.3.0 (Discord)
* EFCore 6.0.10 (C# <-> DB)
* MySQL 8.0.32 (DB)
* ASP.net Blazor (Website)

## Prerequisites
* A basic understanding of C# development. Note that if you come from a Node.js/discord.js background, this will be easy to pick up.
* A basic understanding of Discord bots.
* A basic understanding of git; Branches, Commits, Pull Requests, Merging, and Issues.
* An IDE. [Visual Studio 2022](https://visualstudio.microsoft.com/vs/) is recommended and is available free.

## Repository Workflow
Within the repository, the `production` branch is the branch that reflects what is currently deployed in production and running on LDSG.  
Anything that's ready to be deployed will exist on the `master` branch.  
Any active development will exist on branches from `master`, such as `feature-foobar` or `buxfix-xyz`.  
When you want to work on a new issue, you'll create the related git flow branch based on `master`, push to your new branch as you work, then create a PR back into the `master` branch which will be reviewed.

## Setup (Est. 10-15 minutes after needed installations)
1. Install a MySQL 8.0.32 instance if you don't have one already. Available [here](https://dev.mysql.com/downloads/mysql/).
    * You don't need to create a schema/tables/etc. Just make sure there's an account that has full schema creation permissions (for a development environment, the root account works).
    * Note the Host, Port, Username, and Password. This will go into the bot config later.
2. Create your Discord Application [here](https://discord.com/developers/applications).
    * The bot must have all privileged gateway intents enabled.
    * Take note of the client id, token (bot), and client secret (oauth). This will go into the bot config later.
3. Create your test server (or use the main one - contact GuyInGrey)
    * Invite your bot using this url, as the permissions are set to what Icarus needs, replacing CLIENTIDHERE with your bot's client id: 
 https://discord.com/oauth2/authorize?client_id=CLIENTIDHERE&scope=bot%20applications.commands&permissions=549755678679
    * Create a webhook for logging and errors. Take note of the webhook url. This will go into the bot config later.
3. Clone the repository. The branch you clone depends on what you're doing, though you'll most likely start by cloning master and creating a feature branch for your work from there.
4. Copy `/Icarus/config-example.json` as `/Icarus/config.json`
5. Fill in `config.json` will the needed values as follows:
    * `discord`
        * `token` - Your bot token provided from 
        * `guild` - Your test server id
        * `webhook` - The webhook URL the bot will use for errors. Keep the webhook channel private as it may leak tokens, webhook urls, config values, or other unknowns, at this time
        * `sudoPermitted` - An array of strings. Each string is an ID of a user that can use !sudo. **_IT IS HIGHLY RECOMMENDED TO ONLY ALLOW THE BOT OWNER TO USE THIS, AS IT CAN GRANT FULL COMPUTER CONTROL_**
        * `oauth`
            * `clientId` - Your client id from Discord noted earlier.
            * `clientSecret` - The client secret from Discord noted earlier.
    * `sql`
        * `host`/`port`/`username`/`password` - Basic MySQL connection information for the server you setup that you noted earlier.
        * `database` - The bot will create this DB if it doesn't already exist. Naming it "icarus" works.
        * `autoMigrate` - Recommended true for development environment. This can occasionally lead to data loss and as such it isn't used in production, but will save you time when pulling new commits from other users modifying the model classes and creating DB migrations.
6. Open the project in your IDE by loading `/Icarus.sln`.
7. Build and run the project. In the console log, there will be a line similar to `Now listening on: https://localhost:7237`. Take the last part of it (e.g. `https://localhost:7237`) and append `/signin-discord` (e.g. `https://localhost:7237/signin-discord`). Add this to your Discord Application oauth redirect list.
7. Congratulations! You should be fully setup and ready to begin development.

## Notes
* To open the site, access the https link provided in the console (e.g. `https://localhost:7237`)
* When you need changes made to models/db structure, contact GuyInGrey to create and push those changes to Master. Migrations are a pain to diff/merge when multiple people are making them, so keeping one source of truth/one line for the DB structure is best.
* Adding a `ServerSettingRequired` attribute anywhere lets that setting be configurable and accessible via the site as well as `ServerSettingExtensions.Get...`
* For organization, each module is a collection of partial class files. Each class has a near-empty header file for the attributes and constructor.
* Anytime you're making an embed to respond to the user, use some form of the IcarusEmbed extension methods. This comes prebuilt with a standard for footer, timestamp, color, and author, and pulls the footer from the config file.
* For website modifications, reach out to GuyInGrey.
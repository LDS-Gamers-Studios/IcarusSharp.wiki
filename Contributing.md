# Icarus 6 Contribution Guide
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
* A basic understanding of git. Commits, Pull Requests, Merging, and Issues.
* An IDE. [Visual Studio 2022](https://visualstudio.microsoft.com/vs/) is recommended (This is the only IDE GuyInGrey is familiar with), but Visual Studio Code should also be compatible.
* A [MySQL 8](https://dev.mysql.com/downloads/mysql/) server. To match perfect compatibility, 8.0.32 is recommended.

## Setup (Est. 10-15 minutes after needed installations)
1. Clone the repository.
2. Copy `/Icarus/config-example.json` as `/Icarus/config.json`
3. Fill in `config.json` will the needed values.
    * `discord`
        * `token` - Your bot token provided from [https://discord.com/developers/applications](https://discord.com/developers/applications)
        * `guild` - Your test server id
        * `webhook` - The webhook URL the bot will use for errors. Keep this private as it may leak tokens, webhook urls, or other unknowns
    * `sql`
        * `host`/`port`/`username`/`password`/`database` - Basic MySQL connection information for the server you setup in step 1
4. Open the project in your IDE by loading `/Icarus.sln`.
5. Congratulations! You should be fully setup and ready to begin development.
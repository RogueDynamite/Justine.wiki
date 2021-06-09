# Setup

This page discusses everything necessary to get Justine started.

## Environment Variables
In order for Justine to run, she requires several environment variables to be defined. All of the required variables can be found in the Discord developer portal under the application. In the future, more variables may be added to support more commands.

### Required Variables

`DISCORD_APPLICATION_ID` - When making a Discord application, the application is given an ID. This is for interacting with some API endpoints (such as the one that creates new slash commands).

`DISCORD_BOT_TOKEN` - In order to authenticate with the Discord API, Justine requires the bot token.

`DISCORD_PUBLIC_KEY` - Interactions sent to Justine must also be sent with a digital signature. This signature is verified using this public key.


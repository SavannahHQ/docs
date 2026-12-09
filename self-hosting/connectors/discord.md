# Setting up the Discord connector

**How it connects:** OAuth, which also adds Savannah's bot to your Discord server. The bot does the reading.

## What Savannah asks for

- **OAuth scopes:** `bot` and `guilds`
- **Redirect URI:** `https://savannah.example.org/discord/callback`
- **Bot permissions:** Savannah's sign-in link doesn't ask for any permissions, so the bot joins with only what everyone on the server already has. It needs **View Channels** and **Read Message History** in each channel you want to track (see the last step below).
- **Intents:** Savannah only uses Discord's REST API, not the live gateway. But Discord blanks out the text of messages for any app without the **Message Content** intent, on the REST API too, so turn on **Message Content Intent**. The Server Members and Presence intents aren't needed.

## Register the app

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications) and click **New Application**. Name it "Savannah" (or something similar).
2. Under **OAuth2**, copy the **Client ID** and click **Reset Secret** to get the **Client Secret**. Under **Redirects**, add `https://savannah.example.org/discord/callback` and save.
3. Under **Bot**, click **Reset Token** and copy the bot token. Under **Privileged Gateway Intents**, turn on **Message Content Intent** and save. Turn off **Public Bot**, so only you can add it to a server.
4. Apps in fewer than 100 servers can switch intents on themselves, while a bigger app needs Discord's review. Your Savannah's bot will normally only be in your own server, so this won't apply.

## Settings

| Environment variable | Django setting | What to put in it |
|---|---|---|
| `DISCORD_CLIENT_ID` | `DISCORD_CLIENT_ID` | The OAuth2 Client ID |
| `DISCORD_APP_SECRET` | `DISCORD_APP_SECRET` | The OAuth2 Client Secret |
| `DISCORD_BOT_SECRET` | `DISCORD_BOT_SECRET` | The bot token |

Stock Savannah doesn't read these from the environment, so add them to `savannah/settings.py` (see [Settings](index.html#settings)).

## In Savannah

1. Go to **Sources > Add > Discord**. Discord asks which server to add the bot to. Pick your server (you need **Manage Server** on it) and authorize it.
2. You come back to the server's channel list. Add the text channels to track.
3. In Discord, check that the Savannah bot's role can **View Channels** and **Read Message History** in those channels, especially private ones. If a channel imports nothing, this is the first thing to check.

See the [Discord source](/admin/sources/discord.html) page for more about using it.

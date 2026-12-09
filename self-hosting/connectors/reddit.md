# Setting up the Reddit connector

**How it connects:** OAuth ("web app" type), with a permanent refresh token.

## What Savannah asks for

- **Scopes:** `identity`, `read`, `mysubreddits`
- **Redirect URI:** `https://savannah.example.org/reddit/callback`

## Reddit now approves API access

Since November 2025, under its Responsible Builder Policy, Reddit no longer gives out API access on a self-service basis. New apps have to request approval, and community reports say requests are sometimes turned down. This comes from community posts rather than Reddit's own documentation, so check Reddit's developer pages when you apply.

## Register the app

1. Signed in to Reddit as the account Savannah should read as, go to [reddit.com/prefs/apps](https://www.reddit.com/prefs/apps) and click **create another app...** (you may be sent through the access request first).
2. Choose **web app**, give it a name, and set **redirect uri** to `https://savannah.example.org/reddit/callback`.
3. Click **create app**. The client ID is the string under the app name, and the secret is labeled **secret**.

Reddit asks every app to identify itself with its own user agent, in the form `web:<your app id>:1.0 (by /u/<your reddit username>)`.

## Settings

| Environment variable | Django setting | What to put in it |
|---|---|---|
| `REDDIT_CLIENT_ID` | `REDDIT_CLIENT_ID` | The client ID |
| `REDDIT_CLIENT_SECRET` | `REDDIT_CLIENT_SECRET` | The secret |
| `REDDIT_USER_AGENT` | `REDDIT_USER_AGENT` | Your app's user agent, for example `web:org.example.savannah:1.0 (by /u/your-reddit-username)`. When it isn't set, Savannah sends a generic one without a username. |

Stock Savannah doesn't read these from the environment, so add `REDDIT_CLIENT_ID` and `REDDIT_CLIENT_SECRET` to `savannah/settings.py` (see [Settings](index.html#settings)). Stock Savannah also has no `REDDIT_USER_AGENT` setting, and always sends its own fixed user agent. The setting is part of the changes proposed in [#66](https://github.com/SavannahHQ/Savannah/issues/66).

## In Savannah

Go to **Sources > Add > Reddit**. After you approve, you go straight to the channel list, which starts with Reddit's popular subreddits. Search for your community's subreddit and add it.

# Setting up the X (Twitter) connector

**How it connects:** OAuth 2.0 with PKCE, as a confidential client.

## What Savannah asks for

- **Scopes:** `tweet.read`, `users.read`, `follows.read`, `space.read`, `offline.access`
- **Callback URI:** `https://savannah.example.org/twitter/callback`

## Reading costs money

Savannah reads mentions and hashtags through X's recent search, which isn't available on a free plan. In 2026 X moved its API to pay-per-use (credits are taken for each post read), with free access only for approved public-interest apps. Other sources disagree on the exact rates and monthly caps, so check [X's pricing page](https://docs.x.com/x-api/getting-started/pricing) before deciding.

## Register the app

1. Sign in at the [X Developer Console](https://developer.x.com/) and create a project and app.
2. In the app's **User authentication settings**, click **Set up**. Choose **Read** permissions and the app type **Web App, Automated App or Bot** (a confidential client), set the **Callback URI** to `https://savannah.example.org/twitter/callback` and the **Website URL** to `https://savannah.example.org`.
3. Under **Keys and tokens**, copy the **OAuth 2.0 Client ID and Client Secret**. Don't use the API key and secret, which are for the older OAuth 1.0a.

These steps haven't been checked by walking through the developer console itself.

## Settings

| Environment variable | Django setting | What to put in it |
|---|---|---|
| `TWITTER_CLIENT_ID` | `TWITTER_CLIENT_ID` | The OAuth 2.0 Client ID |
| `TWITTER_CLIENT_SECRET` | `TWITTER_CLIENT_SECRET` | The OAuth 2.0 Client Secret |

Stock Savannah doesn't read these from the environment, so add them to `savannah/settings.py` (see [Settings](index.html#settings)). Until they're set, the Twitter add page shows a server error.

## In Savannah

Go to **Sources > Add > Twitter**, signed in to X as your community's account. The channels offered are mentions of that account, plus hashtags it has used recently. Add the ones you want to track.

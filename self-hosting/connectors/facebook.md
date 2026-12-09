# Setting up the Facebook connector

> **This connector can't be used any more.** Savannah's Facebook connector reads Facebook **Groups** with the `groups_access_member_info` permission. Meta deprecated the Groups API in Graph API v19 and removed it from all versions on April 22, 2024 (this comes from Meta's developer community and a vendor notice rather than Meta's own changelog). The connector also calls Graph API v17.0, which is old enough that Meta has probably retired it. We recommend not setting it up. It's documented here only for completeness.

If Meta ever restores access, this is what it would need.

- **Scopes:** `groups_access_member_info`, `public_profile` (these need Meta's App Review)
- **Valid OAuth redirect URI:** `https://savannah.example.org/facebook/callback`
- **Where to register:** [developers.facebook.com/apps](https://developers.facebook.com/apps), with **Facebook Login** added
- **In Savannah:** **Sources > Add > Facebook**, pick the group, and add it from **Available Channels**.

## Settings

| Environment variable | Django setting | What to put in it |
|---|---|---|
| `FACEBOOK_CLIENT_ID` | `FACEBOOK_CLIENT_ID` | The App ID |
| `FACEBOOK_CLIENT_SECRET` | `FACEBOOK_CLIENT_SECRET` | The App Secret |

Stock Savannah doesn't read these from the environment, so they'd need adding to `savannah/settings.py` (see [Settings](index.html#settings)).

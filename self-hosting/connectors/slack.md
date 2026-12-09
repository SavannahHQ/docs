# Setting up the Slack connector

**How it connects:** OAuth. Savannah reads messages using the token of the person who installs the app.

Savannah uses Slack's current OAuth flow (`oauth/v2/authorize` and `oauth.v2.access`), which is the one a newly created Slack app uses. It has been tested against Slack's documented responses, but not yet against a live workspace.

> **Stock Savannah** uses Slack's older OAuth flow, which was made for Slack's classic apps. Slack no longer lets you create classic apps, so to connect a new Slack app you'll need the updated sign-in that's part of the changes proposed in [#66](https://github.com/SavannahHQ/Savannah/issues/66).

## What Savannah asks for

**User token scopes:**

- `channels:history`, `channels:read` to read public channels and their messages
- `groups:history`, `groups:read` to do the same for private channels the installer is in
- `users:read`, `users:read.email` for names, profiles and email addresses
- `team:read` for the workspace name

**Bot token scope:**

- `commands` for the message shortcuts below. Savannah doesn't keep the bot token.

Two app settings matter.

- **Leave token rotation off.** Savannah keeps the user token and doesn't refresh it, so it won't connect an app with token rotation turned on.
- **Install into a single workspace**, not across an organization on Enterprise Grid. Savannah won't accept an organization-wide install.

(`savannah/settings.py` also has `SLACK_SCOPE` and `GITHUB_SCOPE` settings, but nothing reads them. The lists on this page are what's used.)

## Addresses Slack needs

- **Redirect URL:** `https://savannah.example.org/slack/callback`
- **Interactivity request URL:** `https://savannah.example.org/slack/shortcuts`
- **Message shortcuts**, both pointing at that request URL
  - callback ID `add_note`, which adds the message as a note on the author's Savannah profile
  - callback ID `make_contrib`, which records the message as a contribution

Shortcuts only work once `SLACK_SIGNING_SECRET` is set. A shortcut also only works when the Slack person who uses it is a Savannah manager linked to their Slack identity.

## Register the app

1. Go to [api.slack.com/apps](https://api.slack.com/apps) and sign in to your workspace.
2. Click **Create New App**, choose **From an app manifest**, pick your workspace and paste the manifest below (change the domain first). Or choose **From scratch** and set the same things by hand.
3. Under **Basic Information**, copy the **Client ID**, **Client Secret** and **Signing Secret**.
4. If your workspace requires approval for new apps, ask a **Slack workspace admin** to approve it.
5. Connect Savannah using a **dedicated Slack account** that's a member of only the channels you want to import. Savannah uses that person's own token, and the token can read every private channel the person is in, so don't connect with someone's everyday account.

```yaml
display_information:
  name: Savannah
  description: Community CRM
features:
  bot_user:
    display_name: Savannah
  shortcuts:
    - name: Add note in Savannah
      type: message
      callback_id: add_note
      description: Save this message as a note on the author's profile
    - name: Mark as contribution
      type: message
      callback_id: make_contrib
      description: Record this message as a contribution in Savannah
oauth_config:
  redirect_urls:
    - https://savannah.example.org/slack/callback
  scopes:
    user:
      - channels:history
      - channels:read
      - groups:history
      - groups:read
      - users:read
      - users:read.email
      - team:read
    bot:
      - commands
settings:
  interactivity:
    is_enabled: true
    request_url: https://savannah.example.org/slack/shortcuts
  token_rotation_enabled: false
```

## Settings

| Environment variable | Django setting | What to put in it |
|---|---|---|
| `SLACK_CLIENT_ID` | `SLACK_CLIENT_ID` | The Client ID |
| `SLACK_CLIENT_SECRET` | `SLACK_CLIENT_SECRET` | The Client Secret |
| `SLACK_SIGNING_SECRET` | `SLACK_SIGNING_SECRET` | The Signing Secret (needed for the shortcuts) |
| `SLACK_THREAD_LOOKBACK_DAYS` | `SLACK_THREAD_LOOKBACK_DAYS` | Optional. How many days back Savannah looks for new replies in older threads. The default is 1. |

Stock Savannah reads `SLACK_CLIENT_ID` and `SLACK_CLIENT_SECRET` from the environment, but not `SLACK_SIGNING_SECRET` or `SLACK_THREAD_LOOKBACK_DAYS`. Add those to `savannah/settings.py` if you need them (see [Settings](index.html#settings)).

## In Savannah

Go to **Sources > Add > Slack**. Slack asks you to allow access, then sends you back to the workspace's channel list. Add the channels you want to track. Private channels only appear if the connecting account is a member of them, which is why that account should only be in the channels you want.

See the [Slack source](/admin/sources/slack.html) page for more about using it.

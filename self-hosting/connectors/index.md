# Setting up the connectors

Savannah calls each of its data sources a connector. On savannahcrm.com, SavannahHQ has already registered an app with Slack, GitHub, Discord and the rest, but those apps belong to SavannahHQ, so they won't work for your own copy. For every connector that signs in with OAuth ("Sign in with ..."), you'll need to register **your own app** on that platform and give Savannah the app's ID and secret.

These pages are written for an administrator who's comfortable clicking through developer portals, but doesn't need to read code. The steps on each platform were last checked against the platform's documentation in December 2026, and each page says where something couldn't be checked.

On these pages, `savannah.example.org` stands for the address your Savannah is served from, so replace it with your own. The addresses you give each platform must match exactly, including `https://`, with no slash at the end.

## At a glance

| Connector | How it connects | Callback (redirect) URL to register | Settings |
|---|---|---|---|
| [Slack](slack.html) | OAuth | `https://savannah.example.org/slack/callback` (plus `https://savannah.example.org/slack/shortcuts` for shortcuts) | `SLACK_CLIENT_ID`, `SLACK_CLIENT_SECRET`, `SLACK_SIGNING_SECRET` |
| [GitHub](github.html) | OAuth | `https://savannah.example.org/github/callback` | `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` |
| [Discourse](discourse.html) | API key typed into Savannah | None | None |
| [RSS](rss.html) | Feed or website address typed into Savannah | None | None |
| [Meetup](meetup.html) | OAuth | `https://savannah.example.org/meetup/callback` | `MEETUP_CLIENT_ID`, `MEETUP_CLIENT_SECRET` |
| [Discord](discord.html) | OAuth plus a bot | `https://savannah.example.org/discord/callback` | `DISCORD_CLIENT_ID`, `DISCORD_APP_SECRET`, `DISCORD_BOT_SECRET` |
| [GitLab](gitlab.html) | OAuth | `https://savannah.example.org/gitlab/callback` | `GITLAB_CLIENT_ID`, `GITLAB_CLIENT_SECRET` |
| [Stack Exchange](stackexchange.html) | OAuth | `https://savannah.example.org/stackexchange/callback` | `STACKEXCHANGE_CLIENT_ID`, `STACKEXCHANGE_CLIENT_SECRET`, `STACKEXCHANGE_CLIENT_KEY` |
| [Reddit](reddit.html) | OAuth | `https://savannah.example.org/reddit/callback` | `REDDIT_CLIENT_ID`, `REDDIT_CLIENT_SECRET`, `REDDIT_USER_AGENT` |
| [iCal](ical.html) | Calendar address typed into Savannah | None | None |
| [X (Twitter)](twitter.html) | OAuth 2.0 with PKCE | `https://savannah.example.org/twitter/callback` | `TWITTER_CLIENT_ID`, `TWITTER_CLIENT_SECRET` |
| [Salesforce](salesforce.html) | OAuth, plus a Salesforce package | `https://savannah.example.org/salesforce/callback` | `SALESFORCE_CLIENT_ID`, `SALESFORCE_CLIENT_SECRET`, `SALESFORCE_PACKAGE_URL`, `SAVANAH_NEWSLETTER` |
| [Facebook](facebook.html) | OAuth (no longer usable) | `https://savannah.example.org/facebook/callback` | `FACEBOOK_CLIENT_ID`, `FACEBOOK_CLIENT_SECRET` |

Every connector's pages live under `https://savannah.example.org/<connector>/`, because Savannah uses each connector's internal name in its addresses. That's why the X connector's address says `twitter`.

## Settings

Each environment variable sets the Django setting of the same name, so `GITHUB_CLIENT_ID` in the environment becomes `settings.GITHUB_CLIENT_ID`. With the environment settings from [SavannahHQ/Savannah#71](https://github.com/SavannahHQ/Savannah/pull/71), you put them in `deploy/app.env` (see [Installing Savannah](../install.html#configuration)), or in the environment of every process that runs Savannah if you aren't using the Docker kit.

Stock Savannah reads only `SLACK_CLIENT_ID`, `SLACK_CLIENT_SECRET`, `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET` from the environment. For any other connector, add its settings to `savannah/settings.py` yourself, either reading them from the environment or setting them directly.

```python
STACKEXCHANGE_CLIENT_ID = os.environ.get('STACKEXCHANGE_CLIENT_ID')
STACKEXCHANGE_CLIENT_SECRET = os.environ.get('STACKEXCHANGE_CLIENT_SECRET')
STACKEXCHANGE_CLIENT_KEY = os.environ.get('STACKEXCHANGE_CLIENT_KEY')
```

A connector whose settings aren't set is still listed under **Sources**, but connecting it fails until they are. After changing any settings, restart Savannah (with the Docker kit, `docker compose up -d`).

## Things that apply to every OAuth connector

- **Keep the secrets safe.** Each platform gives you an ID and one or more secrets. Pass them to whoever runs the server through your team's password manager, never in chat, email, tickets or a repository. If a secret ends up somewhere it shouldn't, create a new one on the platform straight away and replace it in Savannah's settings.
- **Start from your own Savannah.** Start the connection while signed in to Savannah at `https://savannah.example.org`, with your community selected. Savannah remembers which community you're adding to in your session, and the session only exists on that domain.
- **Choose the account carefully.** The account you sign in with on the platform is the account Savannah reads data as. Use an account that can see what you want imported, and ideally a shared or service account rather than a person's own login, so the connection keeps working when people move on.
- **Only Savannah needs the secrets.** Put them only in the environment of the processes that run Savannah, which are the web server and the scheduled `manage.py` commands.

## Adding a source in Savannah

This is the same for every connector.

1. In the left-hand menu, choose **Sources**.
2. Click the green **Add** button and pick the connector from the list.
3. Follow the connector's own steps, which are either an OAuth sign-in or a short form.
4. You land on the source's page. Under **Available Channels**, find each channel, repository, category or tag you want and click **Add** next to it. Use **Search...** if the list is long. What you add moves to **Tracked Channels**.
5. Imports run on Savannah's schedule (see [Scheduled jobs](../operating.html#scheduled-jobs)), so data appears after the next run rather than straight away.

See [Sources & Channels](/admin/sources/) for more about channels and channel tags.

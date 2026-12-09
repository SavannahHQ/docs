# Stack Exchange Source

Adding a Stack Exchange source requires you to authenticate with Stack Exchange. 

Once you have authenticated with Stack Exchange, Savannah will ask you which of the sites you are a member of you want to use. Stack Overflow is the most popular of these sites.

![Stack Exchange site options](/images/sources/AddStackExchange.png)


## Channels

Because Stack Exchange sites do not have a concept of channel or category, Savannah uses their concept of Tags instead. You can choose to track one or more of these tags in Savannah. 

> If a question uses more than one of the tags that you are tracking, it will be imported only under the first such tag that it's found, to avoid duplication in Savannah.

## Running your own copy of Savannah

If you run Savannah on your own server rather than using savannahcrm.com, you'll need to register your own app with Stack Exchange before anyone can add this source.

1. Sign in to Stack Apps and register a new app at [https://stackapps.com/apps/oauth/register](https://stackapps.com/apps/oauth/register).
2. Set the `OAuth Domain` to the host name your Savannah runs on, such as `savannah.example.org`, without `https://` or a path. Stack Exchange will only send people back to that domain after they sign in.
3. You can leave `Enable Client Side OAuth Flow` unticked, as Savannah uses the server-side flow.

Once the app is registered, its page shows three values. Savannah needs all three, in these Django settings.

| Stack Apps shows | Savannah setting |
|:-----------------|:-----------------|
| Client Id        | `STACKEXCHANGE_CLIENT_ID` |
| Client Secret    | `STACKEXCHANGE_CLIENT_SECRET` |
| Key              | `STACKEXCHANGE_CLIENT_KEY` |

These settings aren't read from environment variables by default, so add them to `savannah/settings.py`, or wherever you keep your local settings, and restart Savannah.

> The Key isn't secret, as it's sent with every request to give you a higher daily request limit. The Client Secret is, so keep it out of anything you share or commit.

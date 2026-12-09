# Setting up the RSS connector

**How it connects:** a feed or website address typed into Savannah. There's no app to register and no settings to add.

## In Savannah

Go to **Sources > Add > RSS** and fill in the form.

- **Name:** for example "Community blog"
- **Feed or Website URL:** either the feed itself (for example `https://blog.example.org/feed`) or an ordinary page that advertises its feed. If you give a page, Savannah looks for its RSS link and offers that.

Click **Add**, then add the feed from **Available Channels**. Savannah records each post as a contribution by its author.

The feed must be reachable from the internet, and from your server in particular.

RSS feeds only hold their most recent items, so Savannah can't import older history from them (see [Importing older history](../operating.html#importing-older-history)).

See the [Blog source](/admin/sources/rss.html) page for more about using it.

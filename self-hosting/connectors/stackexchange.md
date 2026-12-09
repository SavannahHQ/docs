# Setting up the Stack Exchange connector

**How it connects:** an OAuth app registered on Stack Apps.

## What Savannah asks for

- **Scopes:** `no_expiry` and `private_info`. With `no_expiry` the token never expires, so when you remove a Stack Exchange source from Savannah, also remove Savannah's access in your Stack Exchange account's apps settings.
- **Redirect:** Stack Exchange doesn't take a list of redirect addresses. Instead, it checks that the redirect is on the app's **OAuth Domain**, so set that to your Savannah's host name, such as `savannah.example.org`, without `https://` or a path. Savannah redirects to `https://savannah.example.org/stackexchange/callback`.

## Register the app

1. Sign in to [stackapps.com](https://stackapps.com) and go to [stackapps.com/apps/oauth/register](https://stackapps.com/apps/oauth/register).
2. Fill in the application name and description, set **OAuth Domain** to `savannah.example.org` and **Application Website** to `https://savannah.example.org`.
3. Leave **Enable Client Side OAuth Flow** unticked, as Savannah uses the server-side flow.
4. Register the app. Its page then shows three values, the **Client Id**, **Client Secret** and **Key**, and Savannah needs all three.

This form's current fields haven't been checked against the live page.

## Settings

| Stack Apps shows | Environment variable | Django setting |
|---|---|---|
| Client Id | `STACKEXCHANGE_CLIENT_ID` | `STACKEXCHANGE_CLIENT_ID` |
| Client Secret | `STACKEXCHANGE_CLIENT_SECRET` | `STACKEXCHANGE_CLIENT_SECRET` |
| Key | `STACKEXCHANGE_CLIENT_KEY` | `STACKEXCHANGE_CLIENT_KEY` |

The Key isn't secret, as Savannah sends it with every request to get a much higher daily request quota. The Client Secret is, so keep it out of anything you share or commit.

Stock Savannah uses all three settings but doesn't define them anywhere, so add them to `savannah/settings.py` (see [Settings](index.html#settings)).

## In Savannah

Go to **Sources > Add > Stack Exchange**. After you approve, choose a **Site** from the sites your Stack Exchange account has joined (or choose **other...** and paste a site address, such as `https://stackoverflow.com`), and click **Add**. The channels are tags. Your own tags come first, then the site's popular tags, and the search box finds others. Add your community's tag.

See the [Stack Exchange source](/admin/sources/stackexchange.html) page for more about using it.

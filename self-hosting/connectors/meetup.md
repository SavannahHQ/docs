# Setting up the Meetup connector

**How it connects:** an OAuth client.

## What Savannah asks for

- **Scopes:** none beyond the basic ones.
- **Redirect URI:** `https://savannah.example.org/meetup/callback`

## You'll need Meetup Pro

Meetup's help center says only members with an active **Meetup Pro** subscription can create OAuth clients, and that API access stops when the subscription lapses. People who connect through the client don't need Pro themselves. Meetup also reviews clients and can turn them down. Check whether your community has, or wants, Meetup Pro before spending time here.

## Register the client

1. Sign in to Meetup with the account that holds the Pro subscription.
2. Go to [meetup.com/api/oauth/list](https://www.meetup.com/api/oauth/list/) and create a new OAuth client.
3. Set the **Redirect URI** to `https://savannah.example.org/meetup/callback`, and fill in the name, description and website (`https://savannah.example.org`).
4. Copy the **Key** (the client ID) and **Secret**.

The exact form fields haven't been checked, because the page needs a Pro login.

## Settings

| Environment variable | Django setting | What to put in it |
|---|---|---|
| `MEETUP_CLIENT_ID` | `MEETUP_CLIENT_ID` | The Key |
| `MEETUP_CLIENT_SECRET` | `MEETUP_CLIENT_SECRET` | The Secret |

Stock Savannah doesn't read these from the environment, so add them to `savannah/settings.py` (see [Settings](index.html#settings)).

## In Savannah

Go to **Sources > Add > Meetup**. After you approve on Meetup, you get a list of the groups (and any Pro networks) your Meetup account is a member of. Pick your group or network and click **Add**. A Pro network then lists its groups as channels, and a single group appears as one channel. Use the **Switch Account** link on that form if you signed in to Meetup with the wrong account.

# Setting up the GitLab connector

**How it connects:** an OAuth application. Savannah signs in to **gitlab.com** only, so a self-hosted GitLab isn't supported.

## What Savannah asks for

- **Scopes:** `read_user`, `read_api`
- **Redirect URI:** `https://savannah.example.org/gitlab/callback`

## Register the app

1. On gitlab.com, open your avatar menu, then **Edit profile > Applications**. Or use a group's **Settings > Applications**, so the app belongs to the group.
2. Click **Add new application**. Name it "Savannah", set the **Redirect URI** to `https://savannah.example.org/gitlab/callback`, leave **Confidential** ticked, and tick the scopes `read_user` and `read_api`.
3. Save, and copy the **Application ID** and **Secret**.

## Settings

| Environment variable | Django setting | What to put in it |
|---|---|---|
| `GITLAB_CLIENT_ID` | `GITLAB_CLIENT_ID` | The Application ID |
| `GITLAB_CLIENT_SECRET` | `GITLAB_CLIENT_SECRET` | The Secret |

Stock Savannah doesn't read these from the environment, so add them to `savannah/settings.py` (see [Settings](index.html#settings)).

## In Savannah

Go to **Sources > Add > Gitlab**. Pick a group from the drop-down (or choose **other...** and paste a GitLab group address), click **Add**, then add the projects to track. Savannah imports issues and merge requests.

See the [GitLab source](/admin/sources/gitlab.html) page for more about using it.

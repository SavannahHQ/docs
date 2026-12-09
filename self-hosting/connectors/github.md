# Setting up the GitHub connector

**How it connects:** an OAuth app.

## What Savannah asks for

- **Scopes:** `read:org` and `public_repo`. `public_repo` is broader than Savannah needs, as it grants write access to public repositories, while reading public issues and pull requests needs no scope at all. Savannah only reads.
- **Callback URL:** `https://savannah.example.org/github/callback`

## Register the app

1. On GitHub, go to your organization's **Settings > Developer settings > OAuth Apps**. Registering it under the organization means it isn't tied to one person. A personal account works too, under **Settings > Developer settings > OAuth Apps**.
2. Click **New OAuth App** (or **Register an application**).
3. Fill in the form.
   - **Application name:** Savannah
   - **Homepage URL:** `https://savannah.example.org`
   - **Authorization callback URL:** `https://savannah.example.org/github/callback`
   - Leave **Enable Device Flow** off.
4. Click **Register application**, then **Generate a new client secret**. Copy the **Client ID** and the secret straight away, as GitHub only shows the secret once.
5. If your organization restricts third-party OAuth apps, an organization owner must approve Savannah under **Settings > Third-party Access > OAuth application policy** after the first person connects. Until then, Savannah can't see the organization's repositories.

## Settings

| Environment variable | Django setting | What to put in it |
|---|---|---|
| `GITHUB_CLIENT_ID` | `GITHUB_CLIENT_ID` | The Client ID |
| `GITHUB_CLIENT_SECRET` | `GITHUB_CLIENT_SECRET` | The client secret |

Stock Savannah already reads both of these from the environment.

## In Savannah

Go to **Sources > Add > Github**. After you approve on GitHub, you get a form with an **Organization** drop-down listing the organizations your GitHub account belongs to. Choose yours (or choose **other...** and paste a GitHub address such as `https://github.com/example-org`) and click **Add**. Then add the repositories to track from **Available Channels**. Savannah imports issues and pull requests.

See the [GitHub source](/admin/sources/github.html) page for more about using it.

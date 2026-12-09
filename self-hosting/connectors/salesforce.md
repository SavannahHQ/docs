# Setting up the Salesforce connector

**How it connects:** OAuth, plus a Salesforce package that shows Savannah data inside Salesforce. This is a two-way link, as Salesforce also calls Savannah at `https://savannah.example.org/salesforce/api/member` and `https://savannah.example.org/salesforce/api/company`.

## What Savannah asks for

- **Scopes:** `api`, `refresh_token`, `offline_access`
- **Callback URL:** `https://savannah.example.org/salesforce/callback`

## Things to know first

- The package was published by SavannahHQ, and `SALESFORCE_PACKAGE_URL` has to point to an installable copy of it. It isn't known whether SavannahHQ's package is still available. Without it, Savannah can still connect, but nothing appears inside Salesforce.
- From Salesforce's Spring '26 release, new **Connected Apps** can't be created by default. Salesforce points to **External Client Apps** instead (or to Salesforce Support to turn Connected Apps back on). Savannah hasn't been tested with an External Client App.
- `SAVANAH_NEWSLETTER` (spelled with one N in the middle, as in the code) is the sign-up link on the "not available" page. It's a link, not a secret.

## Register the app

1. In Salesforce **Setup**, open **External Client App Manager** (or **App Manager**, if your org can still create Connected Apps) and create a new app.
2. Turn on OAuth, set the **Callback URL** to `https://savannah.example.org/salesforce/callback`, and add the scopes **Manage user data via APIs (api)** and **Perform requests at any time (refresh_token, offline_access)**.
3. Save, then copy the **Consumer Key** and **Consumer Secret**.

## Settings

| Environment variable | Django setting | What to put in it |
|---|---|---|
| `SALESFORCE_CLIENT_ID` | `SALESFORCE_CLIENT_ID` | The Consumer Key |
| `SALESFORCE_CLIENT_SECRET` | `SALESFORCE_CLIENT_SECRET` | The Consumer Secret |
| `SALESFORCE_PACKAGE_URL` | `SALESFORCE_PACKAGE_URL` | The install link for the Savannah package |
| `SAVANAH_NEWSLETTER` | `SAVANAH_NEWSLETTER` | A sign-up link (any page will do) |

Stock Savannah doesn't read these from the environment, so add them to `savannah/settings.py` (see [Settings](index.html#settings)).

## In Savannah

**Sources > Add > Salesforce** opens a three-step page.

1. **Install** the package into your Salesforce org.
2. **Connect** Savannah to Salesforce (the OAuth sign-in).
3. Savannah shows an **API Token** at the top of the source's page. In Salesforce, set it as the password on the **Savannah CRM API** Named Credential, so Salesforce can read from Savannah.

Data is only shared about people and companies that are already in both systems.

See the [Salesforce source](/admin/sources/salesforce.html) page for more about using it.

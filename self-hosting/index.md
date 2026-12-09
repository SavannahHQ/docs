# Self-hosting Savannah

> These pages describe Savannah with two changes that have been proposed but not yet merged, reading the settings from environment variables ([SavannahHQ/Savannah#71](https://github.com/SavannahHQ/Savannah/pull/71)) and a Docker kit for running it on your own server ([SavannahHQ/Savannah#80](https://github.com/SavannahHQ/Savannah/pull/80)). Until they're merged, you can use them from the [`upgrade/06-deployment` branch](https://github.com/RCheesley/Savannah/tree/upgrade/06-deployment) of the RCheesley/Savannah fork. The notes below explain what's different if you're running stock Savannah.

## Who this is for

Most people use Savannah at [savannahcrm.com](https://savannahcrm.com), where everything on these pages is already taken care of. These pages are for you if you'd rather run your own copy of Savannah on a server you look after, for example because your community wants to keep its data in-house.

Running your own copy means you're responsible for keeping it up to date, backed up and running. Billing is turned off in a self-hosted copy, so there are no plans and every community is unlimited.

## What you'll need

- A Linux server with Docker. 2 vCPUs, 4 GB of RAM and 40 GB of disk are enough for a community of tens of thousands of members.
- A domain name you can add a DNS record to, such as `savannah.example.org`.
- An account with a transactional email provider, for password resets and notification emails.
- Some object storage that speaks the S3 protocol, if you want backups kept off the server (and you should).
- Your own app registered with each platform you want to import from, such as Slack or GitHub. The hosted service's apps belong to SavannahHQ, so they won't work for your copy.

## The pages in this section

- [Installing Savannah](install.html) takes you from an empty server to your first community.
- [Running Savannah](operating.html) covers the scheduled jobs, importing older history, backups, restoring and upgrades.
- [Troubleshooting](troubleshooting.html) has the logs, common problems and a checklist for going live.
- [Setting up the connectors](connectors/) explains how to register an app with each platform and which settings Savannah needs from it.

## How stock Savannah differs

Without the environment settings from #71, Savannah reads only four settings from the environment, which are `SLACK_CLIENT_ID`, `SLACK_CLIENT_SECRET`, `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET`. Everything else, such as the secret key, debug mode, allowed hosts, email and the other connectors' keys, has to be set in `savannah/settings.py` by hand (or in a local settings file that you load from it).

On these pages, every setting is given with both its environment variable name and its Django setting name. They're always the same, so with stock Savannah you can add a line like this to `savannah/settings.py` for any setting you need.

```python
DISCORD_CLIENT_ID = os.environ.get('DISCORD_CLIENT_ID')
```

Stock Savannah also has no `deploy/` folder, so the Docker kit described in [Installing Savannah](install.html) isn't available there. The connector pages still apply, as the steps on each platform are the same.

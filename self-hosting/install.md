# Installing Savannah

This guide runs Savannah on one Linux server with Docker, using the files in the `deploy/` folder. That folder is added by [SavannahHQ/Savannah#80](https://github.com/SavannahHQ/Savannah/pull/80), and until that's merged you can find it on the [`upgrade/06-deployment` branch](https://github.com/RCheesley/Savannah/tree/upgrade/06-deployment) of the RCheesley/Savannah fork.

The image runs Python 3.8, the newest version Savannah's pinned dependencies support. Python 3.8 has reached its end of life and no longer gets updates from the Python project. Moving to a newer Python is planned, so in the meantime keep the rest of the image up to date as described under [Upgrades](operating.html#upgrades).

Everything runs from `deploy/compose.yml`.

| Service | What it does |
| --- | --- |
| `db` | PostgreSQL 16. It can't be reached from outside the server, or from Caddy. Savannah connects as a role that owns its database but isn't a PostgreSQL administrator. |
| `web` | Savannah under gunicorn. When it starts, it runs Django's deployment checks, applies migrations and collects the static files. |
| `scheduler` | The same image, running the periodic jobs (imports, tagging, reports) with [supercronic](https://github.com/aptible/supercronic). |
| `caddy` | The only service with open ports (80 and 443). It gets the HTTPS certificate, forwards requests to `web`, and serves the static files and published media files itself. |
| `backup` | A nightly `pg_dump` and media archive, kept on the server and, if you like, copied encrypted to S3-compatible object storage with [restic](https://restic.net). It's the only service that uses PostgreSQL's administrator account. |

`web` and `scheduler` run as an unprivileged user on a read-only file system, and every service runs without the Linux capabilities it doesn't need.

## Server requirements

- A Linux server with a public IPv4 address. 2 vCPUs, 4 GB of RAM and 40 GB of disk are enough for a community of tens of thousands of members. The importers and the nightly jobs are what use the CPU.
- x86_64 (amd64) or arm64.
- Docker Engine 24 or later with the compose plugin (`docker compose version` prints 2.20 or later). Install it from [Docker's packages](https://docs.docker.com/engine/install/) rather than your distribution's.
- Git.
- A domain name you can add a DNS record to.
- An account with a transactional email provider (SMTP), for password resets and notification emails.

These steps were written for Ubuntu 24.04 LTS, and work the same way on any distribution Docker supports.

## Preparing the server

A few things are worth doing before you install anything.

- **SSH keys only.** Add your public key to `~/.ssh/authorized_keys` and check that you can log in with it. Then set `PasswordAuthentication no`, `KbdInteractiveAuthentication no` and `PermitRootLogin no` in a file such as `/etc/ssh/sshd_config.d/00-hardening.conf`. Keep your current SSH session open, check the configuration and restart SSH.

  ```
  sudo sshd -t && sudo systemctl restart ssh
  ```

  Log in again from a second terminal before you close the first one, so a mistake can't lock you out of the server.
- **A firewall.** Allow SSH, HTTP and HTTPS, and nothing else, with ufw. It covers IPv4 and IPv6.

  ```
  sudo ufw default deny incoming
  sudo ufw default allow outgoing
  sudo ufw allow 22/tcp
  sudo ufw allow 80/tcp
  sudo ufw allow 443
  sudo ufw enable
  ```

  Docker writes its own iptables rules for published ports, and these bypass ufw. That's why `deploy/compose.yml` publishes only Caddy's ports. The database and gunicorn have no published port at all, so no firewall needs to stop them. Don't add `ports:` to `db` or `web`.

  If your hosting provider also offers a network firewall, allow the same ports there. Some of these firewalls, such as OVHcloud's Edge Network Firewall, are stateless. They don't know which packets answer a connection the server opened, so as well as TCP ports 22, 80 and 443 and UDP port 443, they need rules that accept established TCP connections, UDP from source ports 53 (DNS) and 123 (time servers) and ICMP, followed by a rule that refuses everything else.
- **Automatic updates.** Install the operating system's updates automatically.

  ```
  sudo apt install unattended-upgrades
  sudo dpkg-reconfigure --priority=low unattended-upgrades
  ```

  Kernel updates need a reboot, so reboot at a quiet time. The containers come back by themselves (`restart: unless-stopped`).
- **Email.** Don't send mail from the server itself. Many hosting providers block outgoing port 25, and mail from a server's own address is likely to be treated as spam. Send through a transactional provider on port 587 (`EMAIL_USE_TLS=true`) or 465 (`EMAIL_USE_SSL=true`), and set up SPF and DKIM for the sending domain as the provider describes.
- **Backups off the server.** Create a bucket and an access key with an S3-compatible object storage provider, to use for the off-site copies (see [Backups](operating.html#backups)).

## DNS

Create an `A` record (and an `AAAA` record if the server has IPv6) for the name Savannah will use, such as `savannah.example.org`, pointing at the server. Caddy can only get a certificate once the name resolves to the server and ports 80 and 443 are open, so do this first and check it with `dig +short savannah.example.org`.

## Configuration

Get the code and copy the example settings files.

```
git clone -b upgrade/06-deployment https://github.com/RCheesley/Savannah.git /opt/savannah
cd /opt/savannah/deploy
cp .env.example .env
cp app.env.example app.env
cp backup.env.example backup.env
chmod 600 .env app.env backup.env
```

Once #80 is merged, you'll be able to clone `https://github.com/SavannahHQ/Savannah.git` instead.

The settings are split across three files, so each service only sees the secrets it needs.

| File | Holds | Read by |
| --- | --- | --- |
| `.env` | `SITE_DOMAIN`, the database name, Savannah's database role and password, PostgreSQL's administrator and password | Docker Compose, which passes each value only to the services that need it |
| `app.env` | Savannah's settings, such as the secret key, the site, email and connectors | `web` and `scheduler` |
| `backup.env` | Backup times, monitoring addresses, object storage keys and the backup encryption password | `backup` |

Generate every secret with Python's `secrets` module, which gives values without `$` or quotes (Compose would treat a `$` as the start of a variable).

```
python3 -c "import secrets; print(secrets.token_urlsafe(64))"   # DJANGO_SECRET_KEY
python3 -c "import secrets; print(secrets.token_urlsafe(32))"   # each password
```

In `.env`, set `SITE_DOMAIN`, `DATABASE_PASSWORD` and `POSTGRES_ADMIN_PASSWORD`. Compose won't start while any of them is empty. The database and both roles are created with these values the first time it starts, and changing them in `.env` later doesn't change them in PostgreSQL.

In `app.env`, set at least these.

- `DJANGO_SECRET_KEY`, at least 50 characters long. The image won't start with an empty or shorter key.
- `DJANGO_DEBUG=false`. The image won't start `web` or the scheduler otherwise, because Savannah runs in debug mode when the variable isn't set.
- `DJANGO_ALLOWED_HOSTS` (the same name as `SITE_DOMAIN`) and `SITE_ROOT` (`https://` and the name, with no slash at the end).
- `SECURE_HSTS_SECONDS`, which stays at `300` until you've logged in over HTTPS and everything works. Then raise it to `31536000`.
- The email settings, `DEFAULT_FROM_EMAIL`, `SERVER_EMAIL` and `ADMINS`.
- The client IDs and secrets of the connectors you'll use. Each platform's developer console asks for a callback address, which is `https://savannah.example.org/<connector>/callback`, for example `https://savannah.example.org/github/callback`. The [connector pages](connectors/) have the details for each one.
- `MAX_IMPORT_HISTORY_DAYS`, which can be 45 to start with (see [Importing older history](operating.html#importing-older-history)).

gunicorn starts 3 worker processes with one thread each (`GUNICORN_WORKERS`, `GUNICORN_THREADS`). Give it about two workers per CPU. The workers use gunicorn's threaded worker class, so you can raise `GUNICORN_THREADS` later to serve more requests at once with less memory. Check that pages stay correct under load before relying on it.

`backup.env` can stay as it is for now (see [Backups](operating.html#backups)).

Every variable is described in the example files. Keep the three files readable by their owner only (`chmod 600`, owned by the account that runs Compose), and never commit them. `deploy/.gitignore` already ignores them.

### Settings reference

Savannah reads these from `app.env`. Most environment variables set the Django setting of the same name, and the table shows the three that don't. A variable that isn't set, or is empty, keeps Savannah's default. Yes or no settings take `true`, `1`, `yes` or `on` and `false`, `0`, `no` or `off`, and Savannah won't start with a value it doesn't understand.

| Environment variable and Django setting | What it's for |
| --- | --- |
| `DJANGO_SECRET_KEY` (Django setting `SECRET_KEY`) | A long random value, used nowhere else |
| `DJANGO_DEBUG` (Django setting `DEBUG`) | Must be `false` on a live site |
| `DJANGO_ALLOWED_HOSTS` (Django setting `ALLOWED_HOSTS`) | The host names Savannah answers to, separated by commas |
| `SITE_ROOT`, `SITE_DOMAIN`, `SITE_NAME` | The site's address, host name and name, used in links and emails |
| `SYSTEM_USER` | The username Savannah sends system emails as (`admin` by default) |
| `MAX_IMPORT_HISTORY_DAYS` | How far back, in days, the first import of a channel goes |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD`, `EMAIL_USE_TLS`, `EMAIL_USE_SSL`, `EMAIL_BACKEND` | How Savannah sends email |
| `DEFAULT_FROM_EMAIL`, `SERVER_EMAIL`, `ADMINS` | Who email comes from, and who gets error reports |
| `SECURE_HSTS_SECONDS`, `SECURE_HSTS_INCLUDE_SUBDOMAINS`, `SECURE_HSTS_PRELOAD`, `SECURE_SSL_REDIRECT` | HTTPS settings, used only when `DJANGO_DEBUG` is false |
| `LOG_LEVEL` | How much is logged when `DJANGO_DEBUG` is false (`INFO` by default) |
| `GOOGLE_ANALYTICS_ID`, `FONTAWESOME_KIT_URL` | Optional page settings |
| Connector settings | See each [connector page](connectors/) |

With stock Savannah, none of these come from the environment (apart from the Slack and GitHub keys), so set the ones you need in `savannah/settings.py`.

## First start

```
cd /opt/savannah/deploy
docker compose up -d
docker compose ps
```

`up` builds the images first, and the first build takes a few minutes. `web` runs the migrations before gunicorn starts, so it takes a minute to become healthy, and `caddy` and `scheduler` wait for it. You can follow along with `docker compose logs -f web caddy`. When Caddy logs `certificate obtained successfully`, open `https://savannah.example.org/login/`.

Each start prints the results of Django's deployment checks. Five warnings are expected and don't stop anything.

- `W005` and `W021`, because the HSTS header covers this host name only and isn't preloaded.
- `W008`, because Caddy redirects HTTP to HTTPS rather than Django.
- `fields.W340` on `corm.Opportunity.activities`.
- `fields.E010` on `corm.UploadedFile.mapping`, which is reported as a warning despite its name.

Every `manage.py` run, including each scheduled job, also prints a "Loaded plugin" line for each connector and a `CryptographyDeprecationWarning`. That's noise, not a failure.

If `web` keeps restarting, `docker compose logs web` shows why. It's usually a setting in `app.env` that Savannah or the image won't accept (the message names the variable), or an error from Django's deployment checks.

## The first user and the community

Create the administrator. Use the username you set as `SYSTEM_USER` (`admin` by default). Savannah sends its system emails, such as password resets, as that account, and they fail if it doesn't exist.

```
docker compose exec web python manage.py createsuperuser --username admin
```

For a scripted setup, `createsuperuser --noinput` reads the password from `DJANGO_SUPERUSER_PASSWORD`. In bash, read it without echoing it, and pass the variable by name so the password stays out of the shell history and the process list.

```
read -rsp 'Password: ' DJANGO_SUPERUSER_PASSWORD; echo; export DJANGO_SUPERUSER_PASSWORD
docker compose exec -e DJANGO_SUPERUSER_PASSWORD web python manage.py createsuperuser --noinput --username admin --email <address>
unset DJANGO_SUPERUSER_PASSWORD
```

This way doesn't check how strong the password is, so use a long random one.

Then create the community, owned by that user. Either log in and go to `/community/new`, or run this.

```
docker compose exec web python manage.py createcommunity "My Community"
```

`createcommunity` makes the first staff user the owner, or you can pass `--owner_id <user id>` to choose someone else. The community is active straight away, so the scheduled jobs include it. Open `/dashboard/<community id>/`, then add sources under **Sources**.

**Sources** lists every connector, including those whose client ID and secret aren't set in `app.env`. Choosing one of those sends you to the platform without a client ID, which shows an error (Twitter shows a server error instead). Set up a connector's keys before adding it.

The **API Integration** source is for tools that send activity to Savannah themselves, such as Zapier or a script. Add it under **Sources**, and its channels page shows the token. Requests go to `https://savannah.example.org/api/v1/` with the header `Authorization: Token <token>`. Open the community's dashboard before going to the API Integration add page, as that page works out the community from your session. See [API Integrations](/api/) for more.

Invite the other people who will look after the community under **Managers** (`/managers/<community id>/`), and the invitation is sent by email. Only superusers, and staff users with the "Can add Community" permission, can create communities.

Next, read [Running Savannah](operating.html) to see what runs on a schedule and how to set up backups.

# Troubleshooting

This page covers where to look when something isn't working in a copy of Savannah [installed](install.html) with the Docker kit, and has a checklist to run through before you go live. The commands are run from the `deploy/` folder.

## Logs

- `docker compose logs -f web scheduler caddy backup` shows what each service is doing. Docker keeps up to 100 MB of logs for each service.
- Caddy's access logs, in `docker compose logs caddy`, contain the addresses requests came from, so treat them as personal data.
- `docker compose logs -f scheduler` shows when each scheduled job started and ended, and how it finished (see [Scheduled jobs](operating.html#scheduled-jobs)).

## Common problems

- **`web` keeps restarting.** `docker compose logs web` shows why. It's usually a setting in `app.env` that Savannah or the image won't accept (the message names the variable), or an error from Django's deployment checks.
- **Caddy can't get a certificate.** Check that the DNS record points at the server (`dig +short savannah.example.org`) and that ports 80 and 443 are open in every firewall in front of it.
- **Adding a source shows an error from the platform.** The connector's client ID and secret probably aren't set in `app.env`. Set them as described on the [connector's page](connectors/) and run `docker compose up -d`.
- **A channel imports nothing.** Check the connector's page for what the account you signed in with needs to be able to see, then look for the channel's import in `docker compose logs scheduler`.
- **Password reset emails don't arrive.** Check that the account named in `SYSTEM_USER` exists, and that the email settings in `app.env` match your provider's.

## Running commands

- Run a management command with `docker compose exec web python manage.py <command>`. Imports and other scheduled jobs are the exception. Run those in the scheduler container, as described under [Scheduled jobs](operating.html#scheduled-jobs).
- Run Django's deployment checks with `docker compose exec web python manage.py check --deploy`. They also run every time `web` starts, and an error stops it.

## Seeing Django's error pages

To see Django's debug pages while you track down a problem, set `DJANGO_DEBUG=true` and `SAVANNAH_ALLOW_DEBUG=true` in `app.env` and run `docker compose up -d`. Anyone who can reach the site then sees internal details on error pages, so block access to the site or keep it short, and put both settings back afterwards.

## Running a second copy

`deploy/compose.yml` fixes the project name (`savannah-prod`) and the image names (`savannah-app`, `savannah-backup`). A second copy on the same server, such as a staging site, needs its own `name:` and image names, or it replaces the live site's images when it builds.

## Before you go live

- [ ] Only ports 22, 80 and 443 are open, in your hosting provider's firewall (ending with a rule that refuses everything else) and on the server (ufw). Check from another machine with `nmap -Pn <server>`.
- [ ] `db` and `web` have no `ports:` in `compose.yml`, and `docker compose ps` shows published ports only for `caddy`.
- [ ] SSH accepts keys only, and root can't log in.
- [ ] Operating system updates install automatically (`unattended-upgrades`).
- [ ] Secrets are only in `deploy/.env`, `deploy/app.env` and `deploy/backup.env`, which are `chmod 600`, owned by the account that runs Compose, and not in Git.
- [ ] `DJANGO_DEBUG=false`, and `DJANGO_SECRET_KEY` is a long random value used nowhere else.
- [ ] `SECURE_HSTS_SECONDS` has been raised to `31536000` now that HTTPS works.
- [ ] Email goes through a transactional provider with SPF and DKIM.
- [ ] Off-site backups are on, the bucket keeps deleted versions (or the server's key can't delete), `BACKUP_RESTIC_PASSWORD` is stored off the server, backups are monitored, and you've tried a restore.
- [ ] Images are rebuilt with the latest updates at least monthly (see [Upgrades](operating.html#upgrades)).
- [ ] Only people who need one have a superuser account, and everyone who can use the Django admin (`/admin/`) has a strong password.

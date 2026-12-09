# Running Savannah

Once Savannah is [installed](install.html), most of the work happens on a schedule. This page covers what runs and when, how to import older history, and how to back up, restore and upgrade your copy. The commands are run from the `deploy/` folder (for example `/opt/savannah/deploy`).

## Scheduled jobs

The `scheduler` service runs `deploy/crontab` with supercronic. Every job runs `manage.py` through `savannah-job`, which logs a line when the job starts and when it ends, with its exit status and how long it took. You can see them with `docker compose logs -f scheduler`. Times are in UTC.

Run exactly one `scheduler` against a database. Imports take turns through a lock inside that container, so a second scheduler, on this machine or another, could import the same channel twice at once.

| When | Command | Why then |
| --- | --- | --- |
| Every 5 minutes | `process_uploads` | Processes CSV files that people upload for import, so they don't wait long. Only one run at a time. |
| Every 15 minutes | `import all --new` | Gives a source that was just added its first import, instead of waiting up to an hour. |
| Hourly, staggered (slack :02, discord :06, github :10, gitlab :14, discourse :18, stackexchange :22, reddit :26, rss :34, ical :38, meetup :42, twitter :48, facebook :52, salesforce :56) | `import <plugin>` | Imports new activity from every enabled source of that kind, from where the last import stopped. Savannah gives up on a channel after 24 failed imports and on a source after 48, which assumes hourly runs. A plugin with no sources finishes in a second. |
| Daily 00:20 | `tag_conversations` | Applies tag keywords to the past year's conversations. |
| Daily 00:40 | `tag_contributions` | Tags contributions from their conversations. |
| Daily 01:00 | `make_connections` | Works out again who talks with whom. |
| Daily 01:20 | `set_company_info` | Assigns members to companies by email domain. |
| Daily 01:40 | `level_check` | Works out member levels (participant, contributor, core) again for each project. |
| Daily 02:00 | `activity_check` | Lets managers know about members who went quiet or came back. It looks at a one-day window, so it must run exactly once a day. |
| Daily 03:00 | `gift_impact` | Measures the effect of gifts on activity. |
| Daily 03:15 | `event_impact` | Measures the effect of events on activity. |
| Daily 03:30 | `make_insights` | Insights for the dashboard, such as members at risk of burnout, trending tags and new core members. It doesn't repeat an insight it has already made. |
| Daily 04:00 | `make_suggestions` | Suggestions for managers to accept or dismiss, such as merges, tags and follow-ups. |
| Daily 05:30 | `clearsessions` | Deletes expired login sessions. |
| Sundays 05:00 | `update_member_info` | Refreshes member details from each source's API. It makes one API call per member identity, so it runs weekly. |
| Mondays 08:00 | `send_activity_emails` | Emails each manager who has notifications turned on a summary of what they missed since their last visit. |
| 1st of the month 06:00 | `make_reports` | Last month's growth report. It also writes or refreshes last year's annual report. |

The nightly jobs run after the day's imports, in the order the later ones depend on the earlier ones (levels before insights, for example).

Overlapping runs are handled in two ways.

- supercronic never starts a job while its previous run is still going.
- `manage.py import` won't start while another import is running in the same container, whatever the plugin. So every import job, and `update_member_info`, which uses the same API keys and allowances, takes the lock named `import` in `savannah-job`. A job that finds the lock taken waits for it instead of failing. If the lock is still taken after 55 minutes, for example during a long backfill or while GitHub's hourly API allowance resets, the job logs `job skipped`, exits without an error and runs again at its next time. Thanks to the staggered minutes, an import normally finds the lock free.

The demo commands (`make_demo`, `refresh_demo_pool`, `update_demos`, `chown_demo`) are for the hosted demo and aren't scheduled.

To run a job by hand, run it the same way inside the scheduler container.

```
docker compose exec scheduler savannah-job level_check
docker compose exec scheduler savannah-job --lock import import github
```

Always run imports in the scheduler container, never with `docker compose exec web` or `docker compose run`. The lock that keeps imports apart only works inside one container.

To hear about it when a scheduled job fails, set `SAVANNAH_JOB_FAILURE_URL` in `app.env` to an address that accepts a POST, such as a [Healthchecks.io](https://healthchecks.io) check's `/fail` address or a chat webhook.

## Importing older history

The first import of a channel goes back `MAX_IMPORT_HISTORY_DAYS` days, newest activity first. 45 days gets a new installation going in minutes rather than hours. Once it's running, you can bring in a year of history by importing one source at a time again with `--full`, which imports each of the source's channels from `MAX_IMPORT_HISTORY_DAYS` days ago. Activity that's already been imported is updated, not duplicated.

Before you start, there are a few things to know.

- **Don't set up outgoing [webhooks](/admin/webhooks.html) until the backfill is finished.** `level_check` sends one for every member who reaches a new level, and a year of history moves a lot of members up at once.
- **Choose a quiet time.** Only one import runs at a time, so the hourly imports pause while a backfill runs, and catch up afterwards from where they stopped.
- **RSS feeds can't be backfilled.** A feed only holds its most recent items, so the first import takes everything in the feed, however old, whatever `MAX_IMPORT_HISTORY_DAYS` says.
- **Platforms have limits.** Other platforms limit how fast and how far back their APIs can be read, and some plans keep only recent history. A full import pauses five seconds between channels. If a platform starts refusing requests, wait and try again later.

Then work through your sources one at a time.

1. Find the source's ID. It's the number in the address of the source's page under **Sources**, or you can list them all.

   ```
   docker compose exec web python manage.py shell -c "from corm.models import Source; [print(s.id, s.connector, s) for s in Source.objects.all()]"
   ```

2. Run the full import with a year of history. Run it inside `tmux` or `screen`, so it carries on if your SSH connection drops.

   ```
   docker compose exec -e MAX_IMPORT_HISTORY_DAYS=365 scheduler \
       savannah-job --lock import import discourse --full --source 3
   ```

   Use the plugin name of the source (`discourse`, `stackexchange`, `reddit`, `slack`, `github` and so on). Run it in the scheduler container and through `savannah-job --lock import`, as shown. It then waits for any scheduled import that's already running, and the scheduled imports wait for it instead of failing. `-e` sets the longer history for this run only, and the hourly imports keep the value in `app.env`.

3. When it has finished, run the processing that the nightly jobs would do, in this order, so the dashboards reflect the new history.

   ```
   for job in tag_conversations tag_contributions make_connections level_check; do
       docker compose exec scheduler savannah-job "$job"
   done
   ```

4. Go on to the next source.

A good order is Discourse, Stack Exchange, Reddit and Slack, with GitHub last. GitHub's hourly API allowance means a large organization's history can take several hours, with pauses of up to an hour while the allowance resets.

To make every new channel start with a longer history from now on, set `MAX_IMPORT_HISTORY_DAYS` in `app.env` and run `docker compose up -d` to restart the services with it.

## Backups

Every day at `BACKUP_TIME` (02:30 UTC by default), the `backup` service writes two files to the `backups` volume.

- `savannah-db-<time>.dump` is the database, from `pg_dump --format=custom`. It's read back with `pg_restore --list` straight away, so a cut-off dump counts as a failed backup.
- `savannah-media-<time>.tar.gz` holds the media files (community icons, avatars and uploaded import files).

Only the backup service's user can read these files. When off-site copies are turned on, the copy is made first, and then local files older than `BACKUP_KEEP_DAYS` (14) days are deleted. To make a backup now, for example before an upgrade, run this.

```
docker compose exec backup savannah-backup now
docker compose exec backup ls -lh /backups
```

To be warned when backups stop, set `BACKUP_HEARTBEAT_URL` in `backup.env` to an address that a monitoring service expects to be called every day (a [Healthchecks.io](https://healthchecks.io) check, for example), and `BACKUP_FAILURE_URL` to its failure address. The backup service calls the first after every good backup, and the second after a failed one.

The backups volume is on the same disk as the database, so it won't help if you lose the server. For that, turn on off-site copies.

### Off-site copies

When `BACKUP_S3_BUCKET` is set, each nightly backup is also sent to that bucket with restic, which encrypts it on the server with `BACKUP_RESTIC_PASSWORD` before sending it. restic keeps 14 daily, 8 weekly and 12 monthly snapshots (you can change this with the `BACKUP_S3_KEEP_*` settings), and every Sunday it reads back 5% of the stored data to check it. With `BACKUP_S3_BUCKET` empty, this step is skipped and the log says so.

Any S3-compatible object storage works, such as OVHcloud Object Storage, Scaleway, Backblaze B2 or AWS S3.

1. With your storage provider, create a user or access key with read and write rights, and note its access key and secret key.
2. Create a bucket in the region you want. A region away from your server's data center gives you more protection.
3. Make sure the server alone can't remove your backups, so a mistake or a problem on the server can't take the off-site copies with it. There are two ways to do this.
   - Turn on versioning for the bucket, with a lifecycle rule that removes old versions after, say, 30 days, or Object Lock with a retention period. Deleted or overwritten backups can then still be recovered.
   - Give the server a key that can write but not delete, set `BACKUP_S3_PRUNE=false` in `backup.env`, and remove old snapshots from another machine with a key that can (`restic forget --prune` with the same `--keep-*` options). Check that a backup still works with the restricted key.
4. Fill in `backup.env` with your provider's details.

   ```
   BACKUP_S3_ENDPOINT=https://s3.region.example.com
   BACKUP_S3_REGION=region
   BACKUP_S3_BUCKET=savannah-backups
   BACKUP_S3_ACCESS_KEY=...
   BACKUP_S3_SECRET_KEY=...
   BACKUP_RESTIC_PASSWORD=<generated as for the other passwords>
   ```

5. **Store `BACKUP_RESTIC_PASSWORD` somewhere other than the server**, for example in your team's password manager. Without it, nobody can decrypt the off-site copies, including you.
6. Run `docker compose up -d backup` to restart the service with the new settings, then `docker compose exec backup savannah-backup now`. The first run creates the restic repository. You can check it with this command.

   ```
   docker compose exec backup savannah-backup restic snapshots
   ```

### Restoring

You can restore onto a running installation, or onto a new server set up as in [Configuration](install.html#configuration) with the same three settings files.

1. Stop everything that uses the database, and keep `db` and `backup` running.

   ```
   docker compose stop caddy scheduler web
   docker compose up -d db backup
   ```

   On a new server, also build the app image, which step 4 needs, with `docker compose build web`.

2. Choose the backup. Local backups are in `/backups`.

   ```
   docker compose exec backup ls -l /backups
   ```

   If the backup isn't on this server, fetch it from the off-site copy. restic restores the files under their original path, so they appear in `/backups/restore/backups/`.

   ```
   docker compose exec backup savannah-backup restic snapshots
   docker compose exec backup savannah-backup restic restore latest --target /backups/restore
   docker compose exec backup ls -l /backups/restore/backups
   ```

   Use a snapshot ID instead of `latest` for an older one. In the next two steps, use the path of the file you chose, for example `/backups/savannah-db-20261209T023000Z.dump` for a local backup or `/backups/restore/backups/savannah-db-20261209T023000Z.dump` for one fetched from the off-site copy.

3. Restore the database.

   ```
   docker compose exec backup savannah-backup restore-db /backups/savannah-db-20261209T023000Z.dump --yes
   ```

   The dump is restored into a new database first. Only when that has worked is it swapped in under Savannah's database name. The database it replaces is kept under a name ending in `_before_restore_<time>`, which the command prints. If the restore fails, Savannah's database is left as it was. The command won't run while anything else is connected to the database, so stop `web` and `scheduler` as in step 1 (or add `--force` to disconnect them). Once you're happy with the restored data, remove the old database.

   ```
   docker compose exec backup dropdb --maintenance-db=postgres savannah_before_restore_20261209T101500Z
   ```

4. Restore the media files. Extract them as the app's user, so they have the right owner. Use the `scheduler` service, as it runs the same image as `web` but never builds it, so a restore can't pick up newer code by accident.

   ```
   docker compose exec -T backup cat /backups/savannah-media-20261209T023000Z.tar.gz \
     | docker compose run --rm --no-deps -T --entrypoint tar scheduler -xzf - -C /srv/savannah/media
   ```

5. Start everything again with `docker compose up -d`. If the code is newer than the backup, `web` applies any migrations the dump is missing.
6. If you fetched files from the off-site copy, delete them with `docker compose exec backup rm -rf /backups/restore`.

Try a restore on a spare server now and then. A backup that has never been restored is a hope, not a backup.

## Upgrades

```
cd /opt/savannah/deploy
docker compose exec backup savannah-backup now
git pull
docker compose pull db caddy
docker compose build --pull --no-cache
docker compose up -d
docker compose logs -f web
```

- `pull db caddy` fetches the current images for the tags in `compose.yml`. PostgreSQL is pinned to its major version (16), so this brings its minor releases. Caddy is pinned to an exact version, which changes only when `compose.yml` does.
- `build --pull --no-cache` rebuilds Savannah's image and the backup image from freshly pulled base images, and installs the Debian updates published since the last build. Without `--no-cache`, Docker would reuse the layers of the previous build, with the updates as they were then.
- `up -d` replaces the containers whose image or settings changed. `web` applies new migrations and collects the new static files when it starts, and `scheduler` starts again once `web` is healthy.

Run this regularly, at least monthly, even when there's no new Savannah version, to pick up updates to the operating system and libraries in the images. Before upgrading, read the release notes and compare the example files with your settings files for any new settings.

To go back, check out the previous version, build and start it, and if the new version changed the database, restore the backup you made before the upgrade.

Moving to a new PostgreSQL major version needs a dump and restore. Make a backup, stop everything, change the image of `db` (and the `FROM` line of `deploy/backup/Dockerfile`, which must match), remove the `pgdata` volume (`docker volume rm savannah-prod_pgdata`), start `db` and `backup`, and restore as above.

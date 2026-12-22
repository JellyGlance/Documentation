# ![PostgreSQL](../icons/brands/postgresql.svg){ .page-brand } Backup and restore

Create a backup before an update, a restore, or a move to another server. Keep a copy outside the JellyGlance host so a disk failure does not remove both the application and its backups.

Everything below happens on the **Backups** page, opened from **Settings → Backup**. It has four tabs: **Backups**, **Schedule**, **Notifications** and **Locations**.

## Backup types

**Create backup** asks which type to make:

| Type | File | What it holds | Best for |
| --- | --- | --- | --- |
| JSON | `backup_YYYY-MM-DD HH-mm-ss.json.gz` | The tables chosen under **What a backup includes**, as gzip-compressed JSON. Older uncompressed `.json` files can still be restored. | A portable export that restores into any version. |
| Database | `.dump` | A `pg_dump` of the whole database. It can also be restored by hand with `pg_restore`. | Recovering this server's complete database. |
| Full | `.zip` | The database dump, `config.json` (the app settings) and a manifest with checksums. | Moving or recovering a server. |
| Settings | `.jgsettings` | Your configuration and saved keys in one passphrase-protected file. See [Settings files](#settings-files). | Moving configuration to a new server, or recovering after `JWT_SECRET` changed. |

The JSON backup is not a full PostgreSQL dump. Do not assume every table, task log, or external file is included. Database and Full backups need `pg_dump` and `pg_restore` in the image; when they are missing or unusable, the type is greyed out with the reason.

None of the types cover your Jellyfin server, media files, Compose file, environment secrets, or host-mounted folders. Those need their own backup plan.

!!! warning "Treat backup files as sensitive"
    JSON, Database and Full backups contain saved credentials and authentication settings as they are stored. They are not encrypted archives. Store copies privately and encrypt them using your backup storage tooling. Settings files are the exception: they are encrypted with your passphrase.

## Create a backup

1. Sign in with an account allowed to manage backups.
2. Open **Settings → Backup**, choose **Create backup** and pick a type. You can also run **Backup JellyGlance** under **Settings → Tasks**.
3. Wait for completion and check the task log for failures.
4. Download the file from the **Backups** tab, or copy it from the mounted backup folder.
5. Make sure a copy exists outside that folder, either through a [backup location](#off-box-locations) or by hand, and record the application version used to create it.

With the example Compose file, `/app/backups` in the container is `./backups` on the host.

The **Backups** tab lists every file with its type, its contents, which schedule made it (or that it was manual) and where each copy lives. The row menu downloads, restores or deletes a file, and **Copy to** sends it to one location.

## Settings files { #settings-files }

A settings file holds a server's configuration in one passphrase-protected file:

- App settings: integrations, backup schedules and locations, notifications, roles, local accounts, request preferences and the rest of Settings.
- The Jellyfin address and API key, JellyGlance API keys and the login requirement.
- Configuration tables such as webhooks, cleanup rules, collection builders and newsletter setup.

It does not hold library and playback data, history that belongs to one install (audit log, health history, backup records), or the local admin login. Use a JSON, Database or Full backup for data.

Saved keys are decrypted into the file and encrypted again with the receiving server's key when it is restored, so the file works whatever `JWT_SECRET` the new server has. Keys the saving server could not read are marked and need entering again.

To make one, choose **Create backup → Settings** and enter a passphrase of at least 8 characters. To make one automatically, set `JG_SETTINGS_PASSPHRASE` on the server: every Full backup, manual or scheduled, then also writes a settings file next to it.

!!! warning "Keep the passphrase"
    JellyGlance never stores the passphrase and cannot recover it. Without it the settings file cannot be restored.

## Schedules and retention { #scheduling-and-retention }

The **Schedule** tab holds a list of backup schedules. **Add schedule** creates one with:

- a name, shown in the list, on the **Backups** tab and in notifications;
- an on/off switch;
- **Repeat**: daily, weekly or a cron expression, and a time on the server's clock;
- **Backup type**: JSON, Database or Full;
- the locations to copy to: every enabled location, or only the ones you tick;
- its own retention, if you want one.

For example, a daily Full backup to your NAS and a weekly JSON backup to FTP. Only one backup runs at a time; when several are due at once, the others wait. Success and failure notifications are set once for all schedules on the **Notifications** tab, and each message names the schedule.

**Retention** on the same tab removes old backups after each new one, separately for each type:

| Type | Keep newest (default) | Delete after (days) |
| --- | --- | --- |
| JSON | 5 | 0 (never) |
| Database | 3 | 0 (never) |
| Full | 3 | 0 (never) |
| Settings | 5 | 0 (never) |

`0` means no limit. The newest file of each type is always kept. A schedule with its own retention looks after the backups it made; the per-type rules cover everything else, including manual and uploaded backups. The tab shows which files the next run will remove.

**Safety copies** are kept apart from retention: the newest two from restores and the newest two from upgrades.

!!! warning "Retention also applies to uploads"
    Uploaded files of a type count towards that type's rules. Keep long-term archives and migration copies outside `BACKUP_DIR`, or in a remote location.

Check available disk space, directory write permissions, and the date of the latest successful backup. A schedule alone does not prove that a backup completed.

## Off-box locations { #off-box-locations }

Every backup is written to this server's backup folder first, and that copy is always kept. The **Locations** tab shows the folder's path and free space, and lets you add remote locations with **Add location**:

| Location type | How it connects |
| --- | --- |
| WebDAV | HTTPS upload with basic auth (Nextcloud, ownCloud and similar). |
| S3 | Signed upload to any S3-compatible storage. |
| SMB share | A Windows or NAS share, using SMB 3 with NTLMv2. `smbclient` is included in the official image. |
| NFS / mounted folder | A folder inside the container that Docker or the host mounts from an NFS export or another share. It must be a mount point. |
| FTP | Plain FTP, or FTPS with explicit or implicit TLS. |
| SFTP | Password or private key, with an optional pinned host key fingerprint. |

Each location has an on/off switch, its own retention (newest N copies and/or copies newer than N days) and **Test**, which writes and removes a small test file. Retention on a location only deletes files that JellyGlance copied there. Passwords and keys are stored encrypted and never sent back to the browser. Safety copies are not sent off-box.

## Restore tests

Once a week the server restores the newest Database or Full backup into a throwaway database, checks that the tables and settings came back, and drops it again. The live database is not touched. The result shows on the **Backups** tab and on the Health page; **Test restore now** runs one straight away.

The database user needs permission to create databases (`CREATEDB`); without it the result says so. Weekly tests do not run when `JG_DISABLE_SERVER_AUTOMATION=1` is set.

## Restore an existing installation

!!! danger "Restore replaces existing data"
    A JSON restore replaces the data in the backed-up tables. A Database or Full restore replaces everything in the database. Anything saved since the backup was made is lost. Create an independent backup first and test recovery on a separate instance when possible.

1. Save a fresh backup outside the application's backup directory.
2. On the **Backups** tab, choose **Upload backup** or find the file in the list. Uploads accept `.json`, `.json.gz`, `.dump`, `.zip` and `.jgsettings` files.
3. Open the row menu and choose **Restore**:
    - **JSON**: confirm the restore. Start with the same application version that produced it where possible.
    - **Database or Full**: JellyGlance first checks whether the file can be restored here and blocks it when it can't. Type `RESTORE` to confirm. A safety copy of the current database is saved first, and the restore runs as one transaction, so a failure part way changes nothing.
    - **Settings**: enter the passphrase to see what the file holds, choose whether to also use its Jellyfin connection, then restore. Settings in the file replace the same settings here. History, backups and your sign-in are not changed.
4. Wait for the restore result and inspect the log for skipped tables, skipped columns, or errors.
5. Sign in using the restored authentication configuration if prompted.
6. Verify users, watch history, libraries, integrations, and dashboard data. Run the appropriate sync tasks if data needs refreshing.

Older JSON backups without `app_config` do not restore the authentication method. The restore log reports that setup or authentication must be completed again.

## Restore during first run

A new, unconfigured installation can restore during setup, under **Moving from another install?**:

- Upload a JSON backup and wait for the background restore to finish before continuing setup.
- Or choose **Or restore just your settings** with a `.jgsettings` file and its passphrase, before the admin account is created. When the file includes the Jellyfin connection, setup continues straight to admin access.

After setup is complete, use the **Backups** page instead. First-run restore is intentionally unavailable once setup is complete.

## Move to another server

1. Record the running image version and save a verified backup off-host. A Full backup, plus a settings file if `JWT_SECRET` will differ, covers the most.
2. Copy deployment files, environment secrets, and any required `config` files separately. Preserve `JWT_SECRET` if you want the same signing secret.
3. Start a fresh PostgreSQL instance and the same JellyGlance version on the new host using your saved deployment settings.
4. Restore the backup: a JSON backup or settings file during first run, or a Database or Full backup from the **Backups** page.
5. Update service URLs that changed and verify that the new container can reach Jellyfin and all integrations.
6. Check authentication, history, scheduled tasks, backup schedules and locations, and proxy access before changing DNS or stopping the old deployment.
7. Keep the old installation and backup intact until you have verified the new one. Avoid running duplicate scheduled jobs or backups to the same location during cutover.

Do not copy a live PostgreSQL data directory as though it were an ordinary folder. Use a Database or Full backup, or another PostgreSQL-aware backup process, if you need a full database migration.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Backup reports no write permission | `BACKUP_DIR`, the bind mount, and ownership/permissions for the container's runtime user. |
| Export missing from the host | The actual configured backup path and its mount. |
| Database or Full is greyed out | The reason shown next to it: `pg_dump` and `pg_restore` missing, too old, or the database unreachable. |
| Upload rejected | The Backups page accepts `.json`, `.json.gz`, `.dump`, `.zip` and `.jgsettings` files up to 8 GiB. First-run restore accepts JSON files up to 512 MiB. Your proxy may impose a smaller limit. |
| `413` through the proxy | Adjust the proxy upload limit; see [reverse proxy](reverse-proxy.md). |
| Invalid JSON | Copy/download the export again; confirm it was not truncated. |
| Settings file won't open | The passphrase is wrong. It cannot be recovered. |
| Location test fails | The address, share, credentials and, for NFS, that the folder is a mount point inside the container. |
| Restore test says it cannot create a database | Give the database user `CREATEDB`. |
| Authentication changed after restore | `app_config` restores saved authentication settings. Use the restored provider or account. |
| Restore reports skipped fields | Inspect schema/version differences and logs before considering the restore complete. |
| Backup fails with a TLS-only database | See the database TLS limitation in [configuration](../reference/configuration.md#postgresql-tls). |

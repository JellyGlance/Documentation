# ![Docker](../icons/brands/docker.svg){ .page-brand } Updates and recovery

Update the application while keeping the database and persistent folders intact. Treat a change of PostgreSQL major version as a separate migration; see [Upgrade PostgreSQL to 18](#upgrade-postgresql).

## Choose a release

| Image reference | Behaviour |
| --- | --- |
| `ghcr.io/jellyglance/server:latest` | Moving stable-channel tag |
| `ghcr.io/jellyglance/server:beta` | Moving beta-channel tag |
| Published version tag or digest | A specific image you select from the package's published versions |

Read the [application release notes](https://github.com/JellyGlance/Server/releases) before selecting an image. Verify a version tag exists rather than guessing its spelling. Test beta on a separate deployment with its own database and storage.

## Before updating

1. Record the running application version and image reference.
2. Create a [backup](backup-restore.md), copy it outside the app's backup directory, and save deployment files and secrets separately.
3. Check release notes for migration or breaking-change instructions.
4. Wait for active restores, imports, and other important jobs to finish.

## Apply the update

=== "Docker Compose"

    Run from the folder containing your Compose file:

    ```sh
    docker compose pull jellyglance
    docker compose up -d jellyglance
    docker compose ps
    docker compose logs --tail=100 jellyglance
    ```

    These commands target the application service and preserve existing volumes. If pinning a version, change the image reference in Compose first.

=== "Unraid"

    Record the current image/tag and volume mappings. Select the desired published application image in your container configuration and use the platform's update/recreate action. Preserve config, backup, and database storage. Check the container log after startup.

=== "TrueNAS"

    Record the configured image/tag, datasets, and application environment. Update the application image using the deployment mechanism you originally used. Preserve mounted datasets and PostgreSQL data; inspect startup logs before reopening the service.

## Verify the update

- Confirm the expected version is running and the container is not restarting.
- Sign in and inspect Libraries, Users, and recent activity.
- Check an integration and live playback, if available.
- Review task failures, webhook delivery, and backup availability.
- Test the public URL if using a reverse proxy.

## Recover from a failed update

First inspect the application and database logs. Connection errors or missing environment values may be configuration problems rather than a broken image.

### Roll back from the Backups page

When the server starts on a version it has not run before, it saves a database safety copy before the migrations run. While that copy exists, the **Backups** page (**Settings → Backup**) shows the upgrade notice with **Roll back to <version>**:

1. Choose **Roll back to <version>**, type `ROLLBACK` and confirm. The database goes back to how it was before the upgrade; anything changed since then is lost. A safety copy of the current database is saved first.
2. Change the image tag (or install) to that version and restart JellyGlance. The newer version should not keep running on the older database.
3. Work through [Verify the update](#verify-the-update).

Starting the newer version again later is a fresh upgrade, with a new safety copy. The safety copy is not made when `JG_UPGRADE_BACKUP=0` is set, or when it could not be saved; the upgrade notice on the Backups page says so. In that case, use the manual route below.

### Roll back by hand

If the one-click rollback isn't available, or you need to return to an older version some other way:

1. Stop the failing app with `docker compose stop jellyglance`.
2. Preserve its logs and current data for diagnosis.
3. Restore your previous deployment configuration and select the recorded image version/digest.
4. If the new version migrated the schema, restore a compatible pre-update backup into a separate recovery database/deployment. Do not assume an older image can use the migrated database.
5. Follow the [restore procedure](backup-restore.md), verify the recovered instance, then switch traffic back.

Never use `docker compose down -v` as an update or recovery step: it removes named volumes. The application JSON export is not a full database snapshot; choose a PostgreSQL-aware backup when full database recovery is required.

## Upgrade PostgreSQL to 18 {#upgrade-postgresql}

PostgreSQL 18 is the recommended database for JellyGlance. A new major version cannot read data files written by an older one, so changing `postgres:16-alpine` to `postgres:18-alpine` on an existing volume will fail to start. Move the data with a dump and restore instead.

1. Create a JellyGlance [backup](backup-restore.md) and copy it somewhere safe.
2. Stop the app, leaving the old database running:

    ```sh
    docker compose stop jellyglance
    ```

3. Dump the database with the **old** server:

    ```sh
    docker compose exec -T jellyglance-db pg_dump -U postgres -Fc jellyglance > jellyglance.dump
    ```

    Check that `jellyglance.dump` is not empty before continuing.

4. Stop the stack: `docker compose down`. Do not use `-v`; keep the old volume until the upgrade is verified.
5. In your Compose file, change the database image to `postgres:18-alpine` and point it at a **new, empty** volume or folder mounted at `/var/lib/postgresql`, for example `postgres18-data:/var/lib/postgresql`. Declare the new named volume under `volumes:`.
6. Start only the database, then restore the dump into it:

    ```sh
    docker compose up -d --wait jellyglance-db
    docker compose exec -T jellyglance-db pg_restore -U postgres -d jellyglance --no-owner < jellyglance.dump
    ```

7. Start the app with `docker compose up -d` and work through [Verify the update](#verify-the-update).
8. Once everything checks out, remove the old Postgres volume or folder.

If the restore fails, switch the Compose file back to the old image and volume; the old data is untouched.


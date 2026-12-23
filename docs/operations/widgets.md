# ![homarr](../icons/brands/homarr.svg){ .page-brand } Homepage and Homarr widgets

JellyGlance stays the command center. Homepage and Homarr poll compact JSON instead of scraping the UI.

Create a key in **Settings → API Key**, then open **Settings → Homarr & Homepage** to export widgets. That page covers all 36 widgets: pick the **Glance URL** your dashboard reaches JellyGlance on, then copy or download each Homarr JSON file, the Homepage YAML, or a curl command. Filter the list by group, and **Preview** any widget as a Small, Wide, or Tall tile with live data. The files are also listed below. Homarr never puts the key in the export — paste it after import as header `x-api-token`.

New keys default to **widgets-only**: they may `GET` (or `HEAD`) `/api/widgets` and the widget routes under it. Opt into **Widgets + write** when a key also needs the `POST` actions for sessions, downloads, requests, or repair. Full keys keep the previous `/api` behaviour. Existing keys stay full until you change them. The API Key page shows last-used time for each key.

A widgets-only or Widgets + write key can only reach `/api/widgets/*`, `/api/jellyfin/status`, `/api/item-glance`, and the older `/api/ops-digest`, `/api/library-storage`, and `/api/downloads/stitched`. The older routes still work, but use `/api/widgets/*` for new widgets.

A key can have an optional expiry date, set when you create or edit it. The key stops working after the end of that day; clear the date to keep it indefinitely. A dashboard that sends an expired key gets `401` with the code `expired_api_key`.

Over plain HTTP (a LAN IP or a `.local` name) browsers block the clipboard. A newly created key is then shown in full in a selected, read-only field, so you can copy it by hand with Ctrl+C (Cmd+C on Mac) or a long press. Existing keys open in the same field if **Copy key** cannot reach the clipboard.

Interactive docs live in the Glance app at **Settings → API Key**. Try widget routes with your session, or authorize Swagger with **apiKey** (`x-api-token`) and open the **Widgets** tag. The standalone spec UI is also at `/swagger-ui`. `/swagger` in the app opens the API Key page.

Do not put the key in a public iframe URL if the dashboard is on the internet. Prefer a LAN call from Homepage or Homarr.

See the downloadable Homarr widgets and Homepage YAML below. Replace the example host and add your API key in your dashboard settings.

## Snapshot

`GET /api/widgets/homepage` is the all-in-one board. Dedicated routes below are better when you want one feature per tile.

```sh
curl -H "x-api-token: YOUR_KEY" http://jellyglance:3000/api/widgets/homepage
```

```json
{
  "jellyglance": true,
  "sessionsRecent": 0,
  "sessionsToday": 0,
  "sessionsDay": 0,
  "viewersToday": 0,
  "users": 12,
  "libraries": 4,
  "movies": 820,
  "shows": 140,
  "episodes": 4100,
  "addedWeek": 18,
  "downloads": 0,
  "downloadTotal": 0,
  "stalled": 0,
  "digest": 0,
  "digestOk": true,
  "storage": "5.2 TB",
  "storageBytes": 5717460464435,
  "invites": 0,
  "calendarUpcoming": 0,
  "calendarToday": 0,
  "autobrr": 0,
  "jellyfinOk": true,
  "jellyfinName": "Jellyfin",
  "jellyfinVersion": "10.10.7",
  "backupAt": null,
  "updatedAt": "2026-09-06T22:51:59.140Z"
}
```

| Field | Meaning |
| --- | --- |
| `sessionsRecent` | Playback rows in the last 15 minutes |
| `sessionsToday` | Playback rows since midnight |
| `sessionsDay` | Playback rows in the last 24 hours |
| `viewersToday` | Distinct users who played something today |
| `users` | Synced Jellyfin users |
| `libraries` / `movies` / `shows` / `episodes` | Catalog totals |
| `addedWeek` | Library items created in the last 7 days |
| `downloads` | Incomplete queue items |
| `downloadTotal` | All cached queue items |
| `stalled` | Failed, errored, or stalled downloads |
| `digest` | Ops items that need attention |
| `digestOk` | `true` when the digest is empty |
| `storage` / `storageBytes` | Sum of synced library file sizes |
| `invites` | Cached Wizarr invite rows |
| `calendarUpcoming` / `calendarToday` | Arr releases without a file |
| `autobrr` | Cached autobrr hits |
| `jellyfinOk` / `jellyfinName` / `jellyfinVersion` | Last-seen Jellyfin info |
| `backupAt` | Last backup hint from settings |

`GET /api/widgets` lists every token endpoint below.

## Homarr

1. Create a key in **Settings → API Key**. Use **Widgets + write** if you want the action buttons.
2. Download a JSON from **Settings → Homarr & Homepage**, or use the files in the table below.
3. In Homarr: **Management → Custom Widgets → Import**.
4. Edit the source base URL if Glance is not `http://jellyglance:3000`. Files exported from the app already use the **Glance URL** you picked.
5. Paste the Glance API key. Auth type is already `apiKeyHeader` / `x-api-token`.

The files use Homarr's `homarr-custom-widget-v2` format: one JellyGlance source, plus named requests for the data and any actions. Each widget has a Glance banner header, a status badge, stat tiles, tables, or item lists, laid out for small, wide, and tall tiles. Homarr still owns the board chrome.

Some widgets have action buttons. They only work with a **Widgets + write** (or full) key; a widgets-only key gets `403`.

| Widget | Actions |
| --- | --- |
| Now playing | Pause, Resume, and Stop (Stop asks for confirmation) |
| Downloads, Queue list, Stitched queue | Pause and Resume |
| Requests | Approve, Decline, and Retry (Approve and Decline ask for confirmation) |
| Repair | Refresh the item in Jellyfin |

Action buttons run from Homarr only, not from the in-app preview.

| Widget | File | Source |
| --- | --- | --- |
| Overview | [jellyglance-homarr.json](../widgets/jellyglance-homarr.json) | `/api/widgets/homepage` |
| Catalog | [jellyglance-homarr-catalog.json](../widgets/jellyglance-homarr-catalog.json) | `/api/widgets/catalog` |
| Storage | [jellyglance-homarr-storage.json](../widgets/jellyglance-homarr-storage.json) | `/api/widgets/storage` |
| Sessions | [jellyglance-homarr-sessions.json](../widgets/jellyglance-homarr-sessions.json) | `/api/widgets/sessions` |
| Now playing | [jellyglance-homarr-nowplaying.json](../widgets/jellyglance-homarr-nowplaying.json) | `/api/widgets/nowplaying` |
| Viewers | [jellyglance-homarr-viewers.json](../widgets/jellyglance-homarr-viewers.json) | `/api/widgets/viewers` |
| Users | [jellyglance-homarr-users.json](../widgets/jellyglance-homarr-users.json) | `/api/widgets/users` |
| Activity | [jellyglance-homarr-activity.json](../widgets/jellyglance-homarr-activity.json) | `/api/widgets/activity` |
| Watch time | [jellyglance-homarr-watch.json](../widgets/jellyglance-homarr-watch.json) | `/api/widgets/watch` |
| Statistics | [jellyglance-homarr-statistics.json](../widgets/jellyglance-homarr-statistics.json) | `/api/widgets/statistics` |
| Libraries | [jellyglance-homarr-libraries.json](../widgets/jellyglance-homarr-libraries.json) | `/api/widgets/libraries` |
| Recently added | [jellyglance-homarr-recent.json](../widgets/jellyglance-homarr-recent.json) | `/api/widgets/recent` |
| Repair | [jellyglance-homarr-repair.json](../widgets/jellyglance-homarr-repair.json) | `/api/widgets/repair` |
| Item glance | [jellyglance-homarr-item.json](../widgets/jellyglance-homarr-item.json) | `/api/item-glance/:id` |
| Downloads | [jellyglance-homarr-downloads.json](../widgets/jellyglance-homarr-downloads.json) | `/api/widgets/downloads` |
| Stalled | [jellyglance-homarr-stalled.json](../widgets/jellyglance-homarr-stalled.json) | `/api/widgets/stalled` |
| Queue list | [jellyglance-homarr-queue.json](../widgets/jellyglance-homarr-queue.json) | `/api/widgets/downloads` |
| Stitched queue | [jellyglance-homarr-stitched.json](../widgets/jellyglance-homarr-stitched.json) | `/api/widgets/stitched` |
| Calendar | [jellyglance-homarr-calendar.json](../widgets/jellyglance-homarr-calendar.json) | `/api/widgets/calendar` |
| Releases today | [jellyglance-homarr-today.json](../widgets/jellyglance-homarr-today.json) | `/api/widgets/today` |
| Requests | [jellyglance-homarr-requests.json](../widgets/jellyglance-homarr-requests.json) | `/api/widgets/requests` |
| Issues | [jellyglance-homarr-issues.json](../widgets/jellyglance-homarr-issues.json) | `/api/widgets/issues` |
| Invites | [jellyglance-homarr-invites.json](../widgets/jellyglance-homarr-invites.json) | `/api/widgets/invites` |
| autobrr | [jellyglance-homarr-autobrr.json](../widgets/jellyglance-homarr-autobrr.json) | `/api/widgets/autobrr` |
| Transcodes | [jellyglance-homarr-transcodes.json](../widgets/jellyglance-homarr-transcodes.json) | `/api/widgets/transcodes` |
| Maintainerr | [jellyglance-homarr-maintainerr.json](../widgets/jellyglance-homarr-maintainerr.json) | `/api/widgets/maintainerr` |
| Automation | [jellyglance-homarr-automation.json](../widgets/jellyglance-homarr-automation.json) | `/api/widgets/automation` |
| Devices | [jellyglance-homarr-devices.json](../widgets/jellyglance-homarr-devices.json) | `/api/widgets/devices` |
| Health | [jellyglance-homarr-health.json](../widgets/jellyglance-homarr-health.json) | `/api/widgets/health` |
| Ops digest | [jellyglance-homarr-digest.json](../widgets/jellyglance-homarr-digest.json) | `/api/widgets/digest` |
| Jellyfin | [jellyglance-homarr-jellyfin.json](../widgets/jellyglance-homarr-jellyfin.json) | `/api/jellyfin/status` |
| Backup | [jellyglance-homarr-backup.json](../widgets/jellyglance-homarr-backup.json) | `/api/widgets/backup` |
| Webhooks | [jellyglance-homarr-webhooks.json](../widgets/jellyglance-homarr-webhooks.json) | `/api/widgets/webhooks` |
| Jobs | [jellyglance-homarr-jobs.json](../widgets/jellyglance-homarr-jobs.json) | `/api/widgets/jobs` |
| Jellyfin jobs | [jellyglance-homarr-jellyfin-jobs.json](../widgets/jellyglance-homarr-jellyfin-jobs.json) | `/api/widgets/jellyfin-jobs` |
| Newsletter | [jellyglance-homarr-newsletter.json](../widgets/jellyglance-homarr-newsletter.json) | `/api/widgets/newsletter` |

After importing **Item glance**, set the **Jellyfin item ID** option in Homarr's widget options to the id from the item's Jellyfin URL. The in-app preview cannot show this widget because it needs an item id.

Disconnected integrations return zeros or empty lists. `GET /api/widgets/requests` and `GET /api/widgets/issues` call Seerr live. The homepage snapshot does not.

## Homepage

Point `customapi` widgets at the compact URLs. Ready-made YAML with one service per widget: [jellyglance-homepage.yaml](../widgets/jellyglance-homepage.yaml).

The YAML sets the Glance logo and a `list` layout. Homepage still skins the widget; this is as far as `customapi` can go. Remap only works on the main field — pair a second value with `additionalField`.

```yaml
- JellyGlance:
    icon: https://jellyglance.com/project-logo.png
    href: http://jellyglance:3000
    description: Sessions, downloads, alerts, storage
    widget:
      type: customapi
      url: http://jellyglance:3000/api/widgets/homepage
      refreshInterval: 60000
      display: list
      headers:
        x-api-token: YOUR_JELLYGLANCE_API_KEY
      mappings:
        - field: storage
          label: Storage
          format: text
          additionalField:
            field: sessionsRecent
            format: number
            color: theme
        - field: downloads
          label: Downloads
          format: number
          additionalField:
            field: stalled
            format: number
            color: adaptive
        - field: digestOk
          label: Digest
          format: text
          remap:
            - value: true
              to: Clear
            - any: true
              to: Check Glance
          additionalField:
            field: digest
            format: number
            color: adaptive
```

## Other token endpoints

The same `x-api-token` header works on the rest of `/api`. Compact widget sources:

| Endpoint | Returns |
| --- | --- |
| `GET /settings/api-key` | In-app API explorer and Swagger UI |
| `GET /swagger.json` | Swagger 2.0 schema for this install. A published copy is also available: [swagger.json](../reference/swagger.json) |
| `GET /swagger-ui` | Standalone Swagger UI for the same token-auth routes |
| `GET /api/widgets` | Catalog of widget endpoints |
| `GET /api/widgets/homepage` | Combined dashboard snapshot |
| `GET /api/widgets/catalog` | `{ movies, shows, episodes, libraries, addedWeek }` |
| `GET /api/widgets/storage` | `{ totalLabel, upcomingCount, upcomingEstimate }` |
| `GET /api/widgets/sessions` | `{ recent, today, last24h, viewersToday, users }` |
| `GET /api/widgets/nowplaying` | Live Jellyfin sessions watching right now |
| `GET /api/widgets/viewers` | `{ viewersToday, users, today }` |
| `GET /api/widgets/users` | `{ users, admins, activeToday, items[] }` |
| `GET /api/widgets/activity` | Latest playback rows |
| `GET /api/widgets/watch` | `{ hoursToday, hoursWeek, hoursAll }` |
| `GET /api/widgets/statistics` | Top titles and users this week |
| `GET /api/widgets/recent` | Newest library titles |
| `GET /api/widgets/libraries` | `{ totalLabel, libraries[] }` |
| `GET /api/widgets/repair` | Missing posters, logos, runtime, unmatched imports |
| `GET /api/widgets/downloads` | `{ active, stalled, total, items[] }` |
| `GET /api/widgets/stalled` | Stalled queue items |
| `GET /api/widgets/stitched` | Cached queue with client names |
| `GET /api/widgets/calendar` | `{ upcoming, today, estimate, items[] }` |
| `GET /api/widgets/today` | Arr releases due today |
| `GET /api/widgets/requests` | Seerr `{ pending, approved, available, items[] }` |
| `GET /api/widgets/issues` | Seerr `{ open, resolved, total, items[] }` |
| `GET /api/widgets/invites` | Cached Wizarr links |
| `GET /api/widgets/autobrr` | Cached autobrr hits |
| `GET /api/widgets/transcodes` | Tdarr active workers, queue, and errors |
| `GET /api/widgets/maintainerr` | Maintainerr cleanup counts and reclaimable size |
| `GET /api/widgets/automation` | Latest integration health results |
| `GET /api/widgets/devices` | Known Jellyfin clients |
| `GET /api/widgets/health` | Digest plus a live Jellyfin ping |
| `GET /api/widgets/digest` | Ops items that need attention |
| `GET /api/widgets/backup` | Last backup hint |
| `GET /api/widgets/webhooks` | Recent webhook deliveries |
| `GET /api/widgets/jobs` | Latest Glance task runs |
| `GET /api/widgets/jellyfin-jobs` | Live Jellyfin scheduled tasks |
| `GET /api/widgets/newsletter` | Last newsletter send and next digest |
| `GET /api/widgets/cleanuparr` | Cleanuparr strikes, removals, and health (no Homarr file yet) |
| `POST /api/widgets/sessions/stop` | Stop a live session (Widgets + write) |
| `POST /api/widgets/sessions/pause` | Pause or resume a live session with `{ sessionId, paused }` (Widgets + write) |
| `POST /api/widgets/downloads/pause` | Pause or resume a download (Widgets + write) |
| `POST /api/widgets/requests/actions` | Approve, decline, or retry a Seerr request (Widgets + write) |
| `POST /api/widgets/repair/refresh` | Refresh a Jellyfin item (Widgets + write) |
| `GET /api/ops-digest` | `{ ok, count, items[] }` |
| `GET /api/library-storage` | Per-library bytes plus `totalLabel` |
| `GET /api/downloads/stitched` | Queue items matched to Seerr requests |
| `GET /api/jellyfin/status` | Live Jellyfin reachability and version |
| `GET /api/item-glance/:id` | One Jellyfin title correlated with Seerr, Arr, and downloads |

Related item-level correlation lives on `GET /api/item-glance/:jellyfinId` (session cookie or the same API token).

## Practical examples

Use the [API cookbook](../reference/api-cookbook.md) for copyable curl requests, example responses, and dashboard imports.

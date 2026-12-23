---
hide:
  - toc
---

<div class="integration-directory" markdown>

<div class="directory-heading" markdown>

<span class="faq-eyebrow">THE JELLYGLANCE STACK</span>

# Your apps. One place to manage them.

Connect Jellyfin or Emby first, then add the services you use. Browse by category to see what each integration does and where to configure it.

</div>

<div class="directory-start" markdown>

![Jellyfin](icons/selfhst/jellyfin.svg){ .directory-core-logo }

**Start with Jellyfin or Emby** <span class="directory-badge">Required connection</span>

Connect one media server during [first setup](guide/getting-started.md#first-setup). JellyGlance can auto-detect which one the URL belongs to. Optional Requests, Downloads, Transcodes, and Invites pages appear when their services are configured. See [using the Integrations page](#integrations-page) for adding apps, health checks, and outage alerts.

</div>

<div class="directory-tools" hidden>
<label class="faq-search-label" for="integration-search">Find your software</label>
<div class="faq-search-row"><input id="integration-search" type="search" placeholder="Search Sonarr, requests, API keys…" autocomplete="off"><button class="directory-clear" type="button">Clear</button></div>
<div class="directory-filters" role="group" aria-label="Integration category">
<button type="button" data-category="all" aria-pressed="true">All apps</button>
<button type="button" data-category="media-server" aria-pressed="false">Media server</button>
<button type="button" data-category="3rd-party-apps" aria-pressed="false">Media tools</button>
<button type="button" data-category="seerr-apps" aria-pressed="false">Requests</button>
<button type="button" data-category="arr-apps" aria-pressed="false">Automation</button>
<button type="button" data-category="download-clients" aria-pressed="false">Downloads</button>
<button type="button" data-category="notifications" aria-pressed="false">Notifications</button>
<button type="button" data-category="imports-and-digest" aria-pressed="false">Imports & email</button>
</div>
<p class="directory-count" role="status" aria-live="polite"></p>
</div>

<section class="directory-section" data-category="media-server" markdown="1">

## Media server {#media-server}

<p class="directory-caption">Your library starts here</p>

<div class="integration-cards" markdown="1">

<article class="integration-card" id="jellyfin" markdown="1">

![Jellyfin](icons/selfhst/jellyfin.svg){ .integration-card-logo loading=lazy }

### Jellyfin

One of the two supported media servers. Jellyfin can sign people in with Quick Connect.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** First setup, or Settings → Integrations → Media Server

- Choose Jellyfin, or leave Auto-detect on.
- Validate the URL and API key. Default port is `8096`.
- Sync libraries, users, items, and playback. Quick Connect uses the Jellyfin account.

[Link to Jellyfin](#jellyfin)

</details>

[Setup walkthrough →](integrations/jellyfin.md){ .integration-guide-link }

</article>

<article class="integration-card" id="emby" markdown="1">

![Emby](icons/selfhst/emby.svg){ .integration-card-logo loading=lazy }

### Emby

The other supported media server. Emby signs in with a username and password. It does not use Quick Connect.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** First setup, or Settings → Integrations → Media Server

- Choose Emby, or leave Auto-detect on.
- Validate the URL and API key. Default port is `8096`.
- `IS_EMBY_API=true` locks the server type to Emby.

[Link to Emby](#emby)

</details>

[Setup walkthrough →](integrations/jellyfin.md){ .integration-guide-link }

</article>

</div>

</section>

<section class="directory-section" data-category="3rd-party-apps" markdown="1">

## Media tools {#3rd-party-apps}

<p class="directory-caption">Invites, transcodes & housekeeping</p>

3rd party apps live under <strong>Settings &gt; Integrations &gt; 3rd party apps</strong>. They cover invites, transcodes, cleanup, audiobooks, and health checks for the rest of the stack. SickChill stays with the Arr apps as a TV alternative.

<div class="integration-cards" markdown="1">

<article class="integration-card" id="wizarr" markdown="1">

![Wizarr](icons/brands/wizarr.png){ .integration-card-logo loading=lazy }

### Wizarr

Create, copy, open, sync, and manage invite links directly from JellyGlance.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → 3rd party apps

- Base URL and API key. Both are required.
- Test the connection, then save.
- **Invites** appears after Wizarr is connected.

[Link to Wizarr](#wizarr)

</details>

[Setup walkthrough →](integrations/wizarr.md){ .integration-guide-link }

</article>

<article class="integration-card" id="tdarr" markdown="1">

![Tdarr](icons/brands/tdarr.png){ .integration-card-logo loading=lazy }

### Tdarr

Track active transcodes, queued jobs, history, artwork, conversion details, and live progress.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → 3rd party apps

- Tdarr server URL, usually port `8266`. API key is optional unless Tdarr requires one.
- Test the connection, then save.
- **Active Transcodes** appears after Tdarr is connected.

[Link to Tdarr](#tdarr)

</details>

[Setup walkthrough →](integrations/tdarr.md){ .integration-guide-link }

</article>

<article class="integration-card" id="maintainerr" markdown="1">

![Maintainerr](icons/brands/maintainerr.png){ .integration-card-logo loading=lazy }

### Maintainerr

Monitor cleanup collections, scheduled actions, recent activity, storage state, health, and reclaimable space.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → 3rd party apps

- Base URL. API key is optional unless Maintainerr requires one.
- Test the connection, then save.
- The **Maintainerr** page appears after the URL is saved.

[Link to Maintainerr](#maintainerr)

</details>

[Setup walkthrough →](integrations/maintainerr.md){ .integration-guide-link }

</article>

<article class="integration-card" id="cleanuparr" markdown="1">

![Cleanuparr](icons/brands/cleanuparr.webp){ .integration-card-logo loading=lazy }

### Cleanuparr

See Cleanuparr strikes, removals, cleaned downloads, and client and arr health on the Downloads page. Downloads Cleanuparr is already handling skip stuck-download alerts.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → 3rd party apps

- Base URL and API key. Include Cleanuparr's `BASE_PATH` if you set one.
- Test checks `/api/v2/stats`, then save.
- Add JellyGlance as a Gotify notification provider in Cleanuparr for alerts.

[Link to Cleanuparr](#cleanuparr)

</details>

[Setup walkthrough →](integrations/cleanuparr.md){ .integration-guide-link }

</article>

<article class="integration-card" id="unpackerr" markdown="1">

![Unpackerr](icons/brands/unpackerr.webp){ .integration-card-logo loading=lazy }

### Unpackerr

Connect the Unpackerr URL so Glance can health-check extract status next to the download queue. There is no second Unpackerr console.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → 3rd party apps

- URL that answers HTTP. API key is optional.
- Test confirms the URL responded. Extract rules stay in Unpackerr.

[Link to Unpackerr](#unpackerr)

</details>

[Setup walkthrough →](integrations/companion-apps.md#unpackerr){ .integration-guide-link }

</article>

<article class="integration-card" id="kometa" markdown="1">

![Kometa](icons/brands/kometa.png){ .integration-card-logo loading=lazy }

### Kometa

Ping Kometa as a connected overlay/collection service. Status appears on item glance when the URL answers.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → 3rd party apps

- URL that answers HTTP. API key is optional.
- A successful ping shows Kometa as connected on item glance.

[Link to Kometa](#kometa)

</details>

[Setup walkthrough →](integrations/companion-apps.md#kometa){ .integration-guide-link }

</article>

<article class="integration-card" id="notifiarr" markdown="1">

![Notifiarr](icons/brands/notifiarr.png){ .integration-card-logo loading=lazy }

### Notifiarr

Health-only. Connect the Notifiarr API so Glance can confirm the client is reachable. It does not replace Notifiarr's Discord tools.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → 3rd party apps

- API key is required. URL defaults to `https://notifiarr.com` for the hosted service.
- Test confirms the Notifiarr API accepted the key.

[Link to Notifiarr](#notifiarr)

</details>

[Setup walkthrough →](integrations/companion-apps.md#notifiarr){ .integration-guide-link }

</article>

<article class="integration-card" id="recyclarr" markdown="1">

![Recyclarr](icons/brands/recyclarr.png){ .integration-card-logo loading=lazy }

### Recyclarr

Health-only ping for a Recyclarr URL. Glance does not edit quality profiles.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → 3rd party apps

- URL that answers HTTP. API key is optional.
- Glance only pings that URL. It does not edit quality profiles.

[Link to Recyclarr](#recyclarr)

</details>

[Setup walkthrough →](integrations/companion-apps.md#recyclarr){ .integration-guide-link }

</article>

<article class="integration-card" id="autobrr" markdown="1">

![autobrr](icons/brands/autobrr.png){ .integration-card-logo loading=lazy }

### autobrr

Filter hits appear on Downloads next to the client queue. Glance does not configure autobrr filters.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → 3rd party apps

- Base URL and API token. Both are required. Default port is `7474`.
- Recent filter hits show on **Downloads**. Filters stay in autobrr.

[Link to autobrr](#autobrr)

</details>

[Setup walkthrough →](integrations/companion-apps.md#autobrr){ .integration-guide-link }

</article>

<article class="integration-card" id="audiobookshelf" markdown="1">

![Audiobookshelf](https://cdn.jsdelivr.net/gh/selfhst/icons/svg/audiobookshelf.svg){ .integration-card-logo loading=lazy }

### Audiobookshelf

Show who is listening, recent sessions, and newly added audiobooks.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → 3rd party apps

- Base URL and an Audiobookshelf API token. Both are required.
- Create the token under Audiobookshelf **Settings → Users**.
- **Server → Audiobooks** appears after the URL is saved.

[Link to Audiobookshelf](#audiobookshelf)

</details>

[Setup walkthrough →](integrations/audiobookshelf.md){ .integration-guide-link }

</article>

</div>

</section>

<section class="directory-section" data-category="seerr-apps" markdown="1">

## Requests {#seerr-apps}

<p class="directory-caption">Bring requests into your dashboard</p>

Seerr apps live under <strong>Settings &gt; Integrations &gt; Seerr Apps</strong>. Enable Jellyseerr, Overseerr, or both, then add the base URL and API key for each service.

<div class="integration-cards" markdown="1">

<article class="integration-card" id="jellyseerr" markdown="1">

![Jellyseerr](icons/brands/jellyseerr.png){ .integration-card-logo loading=lazy }

### Jellyseerr

Bring request cards, poster metadata, requester context, availability checks, and approval actions into JellyGlance.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → Seerr Apps

- Base URL and the Seerr application API key. Default port is `5055`.
- Enable Jellyseerr, Overseerr, or both. Each one keeps its own URL and key.

[Link to Jellyseerr](#jellyseerr)

</details>

[Setup walkthrough →](integrations/jellyseerr.md){ .integration-guide-link }

</article>

<article class="integration-card" id="overseerr" markdown="1">

![Overseerr](icons/brands/overseerr.png){ .integration-card-logo loading=lazy }

### Overseerr

Handle request triage, source badges, status, and per-request actions without leaving the dashboard.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → Seerr Apps

- Base URL and the Overseerr application API key. Default port is `5055`.
- Use a separate card from Jellyseerr when both are running.

[Link to Overseerr](#overseerr)

</details>

[Setup walkthrough →](integrations/jellyseerr.md){ .integration-guide-link }

</article>

</div>

<details class="integration-group-notes" markdown="1">
<summary>More about requests</summary>

Connected Seerr apps power the dedicated <strong>Requests</strong> page:

- poster-first request cards with requester, status, source, type, and request age
- fast filters for all, approved, available, failed, and partial requests
- search and newest, oldest, or status sorting
- request detail modal with movie, show, season, and episode context when the source provides it
- availability checks against Jellyfin so requests can show Available, Missing, or Partially available
- approve, decline, retry, mark available, and open-in-Seerr actions where the source supports them
- sidebar badge counts for request items that need attention

</details>

</section>

<section class="directory-section" data-category="arr-apps" markdown="1">

## Automation {#arr-apps}

<p class="directory-caption">Keep your media pipeline in view</p>

Arr apps live under <strong>Settings &gt; Integrations &gt; Arr Apps</strong>. Each service accepts a base URL and API key, and the test action reports the app version when the service responds correctly.

<div class="integration-cards" markdown="1">

<article class="integration-card" id="sonarr" markdown="1">

![Sonarr](icons/selfhst/sonarr.svg){ .integration-card-logo loading=lazy }

### Sonarr

Series automation for TV releases, monitored episodes, health checks, calendar entries, and import events.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → Arr Apps

- Base URL and API key from Sonarr **Settings → General → Security**.
- Test the connection, then run **Arr Calendar Sync** when you want a fresh pull.

[Link to Sonarr](#sonarr)

</details>

[Setup walkthrough →](integrations/sonarr.md){ .integration-guide-link }

</article>

<article class="integration-card" id="radarr" markdown="1">

![Radarr](icons/selfhst/radarr.svg){ .integration-card-logo loading=lazy }

### Radarr

Movie automation for release dates, monitored items, health checks, calendar entries, and import events.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → Arr Apps

- Base URL and API key from Radarr **Settings → General → Security**.
- Test the connection, then run **Arr Calendar Sync** when you want a fresh pull.

[Link to Radarr](#radarr)

</details>

[Setup walkthrough →](integrations/radarr.md){ .integration-guide-link }

</article>

<article class="integration-card" id="lidarr" markdown="1">

![Lidarr](icons/selfhst/lidarr.svg){ .integration-card-logo loading=lazy }

### Lidarr

Music automation for release status, monitored artists and albums, calendar context, and health checks.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → Arr Apps

- Base URL and API key. Default port is `8686`.
- Album dates land on **Calendar** after **Arr Calendar Sync**.

[Link to Lidarr](#lidarr)

</details>

[Setup walkthrough →](integrations/lidarr.md){ .integration-guide-link }

</article>

<article class="integration-card" id="readarr" markdown="1">

![Readarr](icons/selfhst/readarr.svg){ .integration-card-logo loading=lazy }

### Readarr

Book automation on the same Arr calendar as Lidarr. Connect the URL and API key; Glance does not become a second Readarr editor.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → Arr Apps

- Base URL and API key. Default port is `8787`.
- Book dates share the **Calendar** with Lidarr after **Arr Calendar Sync**.

[Link to Readarr](#readarr)

</details>

[Setup walkthrough →](integrations/readarr.md){ .integration-guide-link }

</article>

<article class="integration-card" id="bazarr" markdown="1">

![Bazarr](icons/selfhst/bazarr.svg){ .integration-card-logo loading=lazy }

### Bazarr

Subtitle automation status and health checks alongside the rest of the media stack.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → Arr Apps

- Base URL and API key from Bazarr **Settings → General**. Default port is `6767`.
- Status shows on **Automation Health**. Bazarr does not fill the calendar.

[Link to Bazarr](#bazarr)

</details>

[Setup walkthrough →](integrations/bazarr.md){ .integration-guide-link }

</article>

<article class="integration-card" id="prowlarr" markdown="1">

![Prowlarr](icons/brands/prowlarr.png){ .integration-card-logo loading=lazy }

### Prowlarr

Indexer health and connected app sync status alongside the rest of the media automation stack.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → Arr Apps

- Base URL and API key from Prowlarr **Settings → General → Security**. Default port is `9696`.
- Indexer status shows on **Automation Health**.

[Link to Prowlarr](#prowlarr)

</details>

[Setup walkthrough →](integrations/prowlarr.md){ .integration-guide-link }

</article>

<article class="integration-card" id="sickchill" markdown="1">

![SickChill](https://cdn.jsdelivr.net/gh/walkxcode/dashboard-icons/png/sickchill.png){ .integration-card-logo loading=lazy }

### SickChill

Connect and health-check SickChill as optional TV automation. It does not sync the JellyGlance release calendar (use Sonarr for that).

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → Arr Apps → TV alternative

- Base URL and SickChill API key.
- You can set it as the preferred TV agent. Episode dates still come from Sonarr.

[Link to SickChill](#sickchill)

</details>

[Setup walkthrough →](integrations/sickchill.md){ .integration-guide-link }

</article>

</div>

<details class="integration-group-notes" markdown="1">
<summary>More about automation</summary>

Run <strong>Arr Calendar Sync</strong> from <strong>Settings &gt; Tasks</strong> when you want to force a fresh pull from Sonarr, Radarr, Lidarr, or Readarr.

</details>

</section>

<section class="directory-section" data-category="download-clients" markdown="1">

## Downloads {#download-clients}

<p class="directory-caption">Torrent & Usenet queues</p>

Download clients live under <strong>Settings &gt; Integrations &gt; Download Clients</strong> and feed the dedicated <strong>Downloads</strong> page.

<div class="integration-cards" markdown="1">

<article class="integration-card" id="qbittorrent" markdown="1">

![qBittorrent](icons/selfhst/qbittorrent.svg){ .integration-card-logo loading=lazy }

### qBittorrent

Torrent queue monitoring with URL, username, and password credentials.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → Download Clients

- Web UI URL, username, and password.
- Add the client from the Download Clients list, test, then save.

[Link to qBittorrent](#qbittorrent)

</details>

[Setup walkthrough →](integrations/download-clients.md){ .integration-guide-link }

</article>

<article class="integration-card" id="transmission" markdown="1">

![Transmission](icons/selfhst/transmission.svg){ .integration-card-logo loading=lazy }

### Transmission

Torrent queue monitoring with URL, username, and password. Supports add, pause, and remove.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → Download Clients

- Service URL, username, and password.
- Supports add, pause, and remove after **Download Queue Sync**.

[Link to Transmission](#transmission)

</details>

[Setup walkthrough →](integrations/download-clients.md){ .integration-guide-link }

</article>

<article class="integration-card" id="deluge" markdown="1">

![Deluge](icons/selfhst/deluge.svg){ .integration-card-logo loading=lazy }

### Deluge

Torrent queue monitoring with URL and password. Supports add, pause, and remove.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → Download Clients

- Web UI URL and password.
- Supports add, pause, and remove after **Download Queue Sync**.

[Link to Deluge](#deluge)

</details>

[Setup walkthrough →](integrations/download-clients.md){ .integration-guide-link }

</article>

<article class="integration-card" id="sabnzbd" markdown="1">

![SABnzbd](icons/selfhst/sabnzbd.svg){ .integration-card-logo loading=lazy }

### SABnzbd

Usenet queue monitoring with URL and API key credentials, including pause and remove.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → Download Clients

- Service URL and API key.
- Supports pause and remove after **Download Queue Sync**.

[Link to SABnzbd](#sabnzbd)

</details>

[Setup walkthrough →](integrations/download-clients.md){ .integration-guide-link }

</article>

<article class="integration-card" id="nzbget" markdown="1">

![NZBGet](icons/selfhst/nzbget.svg){ .integration-card-logo loading=lazy }

### NZBGet

Usenet queue monitoring with URL and API key. Supports add, pause, and remove.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → Download Clients

- Service URL, plus the Restricted username and password from NZBGet **Settings → Security**.
- Supports add, pause, and remove after **Download Queue Sync**.

[Link to NZBGet](#nzbget)

</details>

[Setup walkthrough →](integrations/download-clients.md){ .integration-guide-link }

</article>

<article class="integration-card" id="rtorrent" markdown="1">

![rTorrent](https://cdn.jsdelivr.net/gh/selfhst/icons/svg/rtorrent.svg){ .integration-card-logo loading=lazy }

### rTorrent

Torrent queue monitoring through XML-RPC, with username and password. Supports add, pause, and remove.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Integrations → Download Clients

- HTTP URL of the XML-RPC endpoint, plus username and password.
- JellyGlance tries `/RPC2` on that URL, then the URL itself.
- A bare SCGI socket needs an HTTP front end such as ruTorrent first.

[Link to rTorrent](#rtorrent)

</details>

[Setup walkthrough →](integrations/download-clients.md){ .integration-guide-link }

</article>

</div>

<details class="integration-group-notes" markdown="1">
<summary>More about downloads</summary>

The Downloads page supports magnet links, torrent URLs, and torrent file uploads. Queue sync refreshes active, queued, completed, and failed state for qBittorrent, Transmission, Deluge, rTorrent, SABnzbd, and NZBGet.

</details>

</section>

<section class="directory-section" data-category="notifications" markdown="1">

## Notifications {#notifications}

<p class="directory-caption">Send updates where you need them</p>

<div class="integration-cards" markdown="1">

<article class="integration-card" id="discord-compatible" markdown="1">

![Discord-Compatible](icons/selfhst/discord.svg){ .integration-card-logo loading=lazy }

### Discord-Compatible

Send JellyGlance events to Discord-style webhook endpoints for task, sync, media, and health updates.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Webhooks

- Discord incoming webhook URL for the channel that should receive events.
- Choose events, save, and send a test.

[Link to Discord-Compatible](#discord-compatible)

</details>

[Setup walkthrough →](operations/notifications.md){ .integration-guide-link }

</article>

<article class="integration-card" id="gotify-style" markdown="1">

![Gotify-Style](icons/selfhst/gotify.svg){ .integration-card-logo loading=lazy }

### Gotify-Style

Send operational alerts to Gotify-style webhook targets for self-hosted notification flows.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Webhooks

- Gotify application token on the `/message` URL.
- Add a test send and confirm it in delivery history.

[Link to Gotify-Style](#gotify-style)

</details>

[Setup walkthrough →](operations/notifications.md){ .integration-guide-link }

</article>

<article class="integration-card" id="ntfy" markdown="1">

![ntfy](icons/brands/ntfy.svg){ .integration-card-logo loading=lazy }

### ntfy

Send operational alerts to ntfy topic URLs such as `https://ntfy.sh/your-topic`.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Webhooks

- Topic URL such as `https://ntfy.sh/your-topic`.
- For a protected topic, add an `Authorization: Bearer` header.

[Link to ntfy](#ntfy)

</details>

[Setup walkthrough →](operations/notifications.md){ .integration-guide-link }

</article>

<article class="integration-card" id="telegram" markdown="1">

![Telegram](icons/brands/telegram.svg){ .integration-card-logo loading=lazy }

### Telegram

Send the same event set to a Telegram bot using the Bot API sendMessage URL with `chat_id`.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Webhooks

- Bot API `sendMessage` URL with the bot token and `chat_id`.
- The bot must be allowed to post in that chat.

[Link to Telegram](#telegram)

</details>

[Setup walkthrough →](operations/notifications.md){ .integration-guide-link }

</article>

<article class="integration-card" id="pushover" markdown="1">

![Pushover](icons/brands/pushover.png){ .integration-card-logo loading=lazy }

### Pushover

Send the same event set to Pushover using `https://api.pushover.net/1/messages.json?token=APP_TOKEN&user=USER_KEY`.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Webhooks

- `https://api.pushover.net/1/messages.json?token=APP_TOKEN&user=USER_KEY`
- Keep the full URL private and confirm delivery with the test action.

[Link to Pushover](#pushover)

</details>

[Setup walkthrough →](operations/notifications.md){ .integration-guide-link }

</article>

</div>

<details class="integration-group-notes" markdown="1">
<summary>More about notifications</summary>

Common event groups include:

- task started, completed, and failed
- Jellyfin full sync and recently added sync
- playback reporting import completed or failed
- Arr calendar refresh
- download started, completed, or failed
- integration health warning
- library scan completed

</details>

</section>

<section class="directory-section" data-category="imports-and-digest" markdown="1">

## Imports & email {#imports-and-digest}

<p class="directory-caption">Keep your history. Share what’s new.</p>

<div class="integration-cards" markdown="1">

<article class="integration-card" id="tautulli-imports" markdown="1">

![Tautulli Imports](icons/brands/tautulli.png){ .integration-card-logo loading=lazy }

### Tautulli Imports

Upload backups, preview history, skip duplicates, and manually match unmatched watch history to current Jellyfin media.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Imports → Tautulli

- Upload a Tautulli backup, preview it, then import.
- Match leftover users and titles to current Jellyfin media. Existing Glance rows are kept.

[Link to Tautulli Imports](#tautulli-imports)

</details>

[Setup walkthrough →](integrations/imports.md#tautulli){ .integration-guide-link }

</article>

<article class="integration-card" id="jellystat-imports" markdown="1">

![Jellystat Imports](icons/brands/database-import-outline.svg){ .integration-card-logo loading=lazy }

### Jellystat Imports

Upload a Jellystat backup, preview history, and match leftover users to current Jellyfin accounts.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Imports → Jellystat

- Upload a Jellystat backup and review the preview before importing.
- Match unmatched users to Jellyfin users. Existing Glance rows are kept.

[Link to Jellystat Imports](#jellystat-imports)

</details>

[Setup walkthrough →](integrations/imports.md#jellystat){ .integration-guide-link }

</article>

<article class="integration-card" id="jellyfin-history" markdown="1">

![Jellyfin history](icons/selfhst/jellyfin.svg){ .integration-card-logo loading=lazy }

### Media server history

Read played and in-progress items from the connected Jellyfin or Emby server. No Playback Reporting plugin is required.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Imports → Jellyfin

- Preview, then sync selected users. Existing history rows are skipped.
- Optional automatic sync on a 6-hour, 12-hour, daily, or weekly interval.

[Link to media server history](#jellyfin-history)

</details>

[Setup walkthrough →](integrations/imports.md#jellyfin-history){ .integration-guide-link }

</article>

<article class="integration-card" id="trakt" markdown="1">

![Trakt](icons/brands/trakt.svg){ .integration-card-logo loading=lazy }

### Trakt

Link Trakt accounts to media-server users and import watch history with a device code or a file upload.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Imports → Trakt

- Save a Trakt client ID and secret. Redirect URI is `urn:ietf:wg:oauth:2.0:oob`.
- Each Trakt account maps to one Jellyfin or Emby user.

[Link to Trakt](#trakt)

</details>

[Setup walkthrough →](integrations/imports.md#trakt){ .integration-guide-link }

</article>

<article class="integration-card" id="newsletter-digest" markdown="1">

![Newsletter Digest](icons/brands/email-outline.svg){ .integration-card-logo loading=lazy }

### Newsletter Digest

Configure SMTP, generate previews, send tests, track send history, and deliver weekly or monthly JellyGlance summaries.

<details class="integration-setup" markdown="1">
<summary>Configuration details</summary>

**Open:** Settings → Newsletter

- SMTP host, port, username, password, and sender address.
- Preview a digest, send a test, then schedule weekly or monthly delivery.

[Link to Newsletter Digest](#newsletter-digest)

</details>

[Setup walkthrough →](integrations/newsletter.md){ .integration-guide-link }

</article>

</div>

<details class="integration-group-notes" markdown="1">
<summary>More about imports & email</summary>

Imported rows that cannot be matched automatically are surfaced in both <strong>Settings &gt; Imports</strong> and <strong>Repair</strong>. Tautulli covers title and user matching. Jellystat covers user matching. Trakt links each account to one media-server user. The Jellyfin import tab reads play state from the connected server.

Newsletter content includes recently added media, weekly watch stats, active viewers, and repair status.

</details>

</section>

## Using the Integrations page {#integrations-page}

**Open:** Settings → Integrations

The page opens with a summary of every app: **Connected**, **Needs attention**, **Not configured**, and the total number of connectors. Below it, tabs group the apps by what they do: **Media Server**, **Arr Apps**, **Seerr Apps**, **Download Clients**, **3rd party apps**, and **Metadata**. Each tab shows how many apps it has set up. When some of them need attention, the tab shows that number instead.

The list tabs share the same layout:

- A search box (**Search by name or address**) and status chips: **All**, **Connected**, **Needs attention**, **Not configured**.
- One row per app with its **Address**, **Status**, and **Health**. Configured apps are listed first.
- **Test all**, **Export**, and **Import** buttons. **Test all** tests every connected app. Export and import move your integration settings as a JSON file.

**Arr Apps** splits into **Library automation** (Sonarr, Radarr, Lidarr, Readarr), **Indexers and subtitles** (Prowlarr, Bazarr), and **TV alternative** (SickChill). **3rd party apps** splits into Media and transcoding, Users and invites, Cleanup, Arr helpers, and Audiobooks. Each group shows how many of its apps are connected. **Metadata** holds the TMDB, Trakt, and Letterboxd settings.

An app counts as **Needs attention** when it has an address but isn't answering, or when its most recent health check failed. It no longer keeps an old **Connected** badge after a check fails.

### Add and test an integration {#add-an-integration}

1. Open the tab for the app.
2. For an app already in the list, select **Set up** on its row. To add another Sonarr, Radarr, Lidarr, Readarr, Prowlarr, or Bazarr, use **Add instance** on **Arr Apps**. To add a download client, use **Add client** on **Download Clients**. You can add the same client more than once.
3. Enter the **URL**, including `http://` or `https://` and the port. Add the API key, or the username and password for clients that use them. Keys are stored encrypted on the server.
4. Optionally give the instance a **Name**, which helps when you run more than one. Arr instances can also have **Tags** such as `4k` or `anime` to filter the calendar. For Bazarr, **Serves** sets which Sonarr and Radarr it handles.
5. Select **Test connection** to check the details without saving, then **Save**.

To change a saved app, use **Edit** or the **Test** button on its row. When a key is already saved, leave the key field blank to keep it. **Remove**, then **Yes, remove**, deletes an added instance's or client's settings from JellyGlance. The app itself is not touched.

### Health checks {#integration-health}

Every **Save** runs a health check straight away and records it in the app's health history. The row then shows the result. A failed check reads `Saved, but health check failed:` followed by the reason.

The **Health** column shows a small strip of recent checks, with the percentage that passed and when the app was last checked. If the latest check failed, it shows **Failing since** and the time it started failing. Open the health cell to see **Recent checks**: the last few results, each with its time and message. Before any check has run, the row shows **No checks yet**.

Separately, JellyGlance checks every configured app's address every five minutes. The **Recent checks** panel also shows uptime from these checks for the last 30 days, for example `Up 99.6% over 30 days · 2 outages · 1 this week · longest 25 m`. An outage is two or more failed checks in a row.

### App outage alerts {#outage-alerts}

When Jellyfin or a configured app fails two of the five-minute checks in a row after being up, JellyGlance sends one alert. It sends another when the app answers again. If several apps go down in the same check, you get one message that lists them all, not one per app.

Alerts are delivered in two places:

- **In JellyGlance**, as notifications in the **App outages** category under **Settings → Notifications**. This category is on by default.
- **Through webhooks** that have the **Integration health warning** event enabled. No extra setup is needed for webhooks that already receive that event.

See [notifications and webhooks](operations/notifications.md#built-in-alerts) for how to choose and route these alerts.

### Saved keys that can no longer be read {#unreadable-keys}

Saved integration keys are encrypted with `INTEGRATION_SECRET_KEY`, or with `JWT_SECRET` when that is not set. If either value changes, the keys saved before the change can no longer be decrypted. JellyGlance never overwrites those keys. Instead:

- The affected rows show **Key needed** and count as **Needs attention**.
- The attention strip at the top of the list says that some saved API keys can no longer be read, usually because `JWT_SECRET` or `INTEGRATION_SECRET_KEY` changed.
- **Settings → Health** shows a failing **Saved API keys** check that names the affected apps. The server log also lists them at startup.

To fix it, select **Re-enter keys** in the attention strip. The **Re-enter saved keys** form lists every affected app. Paste each API key or password, leave a field empty to skip that app, then select **Save and test**. The keys are saved encrypted and every app is tested again. You can also enter a key by editing each app marked **Key needed**.

!!! tip "Keep the keys readable"
    Set `INTEGRATION_SECRET_KEY` once and keep it stable, so a later `JWT_SECRET` change doesn't affect saved keys. See [configuration](reference/configuration.md#secrets-and-backups).

## Access and background jobs {#access-and-jobs}

See the [task reference](reference/tasks.md) for the full job catalog and [notifications guide](operations/notifications.md) for destination setup.


**Jellyfin Quick Connect**
Users approve login from Jellyfin and inherit the JellyGlance role assigned on the Users page.

**Local JellyGlance Users**
Local accounts can be created for admin, manager, viewer, and custom role workflows.

**OIDC Authentication**
OIDC login uses an external identity provider and matches the identity to a Jellyfin user. See [authentication and permissions](guide/authentication.md).

### Background Jobs

| Task | Purpose |
| --- | --- |
| Recently Added Items Sync | Refreshes fresh Jellyfin media shelves |
| Complete Jellyfin Sync | Syncs users, libraries, items, seasons, episodes, and metadata |
| Playback Reporting Import | Imports Jellyfin Playback Reporting Plugin rows |
| Integration Sync | Refreshes connected integration status |
| Arr Calendar Sync | Pulls release calendar data from Sonarr, Radarr, Lidarr, and Readarr |
| Download Queue Sync | Pulls active download queues from connected clients |
| Integration Health Check | Sends an integration health warning to webhooks when apps still need setup or testing, plus the ops digest |
| Newsletter Campaigns | Every five minutes, sends campaigns that are due and any automatic emails that are switched on |
| Webhook Health Check | Sends a test event through enabled task webhooks and records delivery status |
| Backup JellyGlance | Creates a JellyGlance backup |
| Refresh Dashboard Stats | Refreshes cached dashboard and statistics views |
| Clear Stale Task Logs | Marks interrupted task logs as stale |

<p class="directory-empty" hidden>No matching integrations. Try a different search or clear the category filter.</p>

</div>

# Android app

**JellyGlance Companion** is the official Android app for JellyGlance. It shows the same server as the web dashboard: what's playing, statistics, requests, downloads, health and, for administrators, the server tools. It adds home-screen widgets, a Quick Settings tile and notifications. The current release is v1.0.9, and the app is available in English and 53 other languages.

The app talks only to your JellyGlance server (and, if you link it, your Jellyfin server). Nothing goes through a third-party service.

## Install

1. Download `JellyGlance-Companion-vX.Y.Z.apk` from [Companion-App releases](https://github.com/JellyGlance/Companion-App/releases) on the phone.
2. Open it and allow installs from that source when Android asks.
3. Enter your JellyGlance address, the same one you open in a browser, then sign in.

If JellyGlance is already set up on another phone, open **Settings → Connection → Set up another phone** there and scan the QR code instead. The code carries the server address and your preferences, never your sign-in or API key.

The app checks for new releases once a day and when Home opens. It downloads the APK, checks it against the release's `.sha256` file and hands it to Android's installer. **Settings → About & disconnect → App updates** has **Check now** and the automatic-check switch.

Android 8.0 or newer is required.

## Server address

Use the address people use for the web dashboard, including any base path, for example `https://glance.example.com` or `http://192.168.1.20:3000`.

| Address | What the app does |
| --- | --- |
| `https://` with a public certificate | Connects normally. |
| `https://` with a self-signed certificate | Turn on **Allow self-signed certificates**. The app trusts the certificate it sees the first time and refuses any other certificate for that address afterwards. |
| `http://` | Allowed, for servers on your home network or a VPN. Passwords, session tokens and API keys are not encrypted on the way, so don't use plain `http://` for a server reachable from the internet; put it behind a [reverse proxy](../operations/reverse-proxy.md) with HTTPS instead. |

## Sign in

The app offers the sign-in methods your server has turned on under **Settings → Security**. See [Authentication and permissions](authentication.md) for setting them up.

| Server sign-in method | In the app |
| --- | --- |
| Jellyfin Quick Connect | Tap **Quick Connect**, then approve the code in Jellyfin (your profile → Quick Connect) or open the link on a device already signed in to Jellyfin. |
| Jellyfin or Emby password | Enter your media-server username and password. They go to JellyGlance, which checks them with the media server. The app doesn't keep the password. |
| Local account | Enter the JellyGlance username and password. |
| OIDC | Not supported in the app yet. Create an API key for the phone instead (see below). |

Signing in gives the app a JellyGlance session, the same kind of token the web dashboard uses. How long it lasts depends on how you signed in:

- **Quick Connect or Jellyfin/Emby password:** the session lasts 7 days and renews itself. Once half of it has passed, the app asks the server for a fresh one when you open the app or during a background check. The server checks your role and permissions again at each renewal, so a disabled account can't stay signed in. (Web dashboard sessions last 12 hours.)
- **Local account:** the session doesn't expire, so there is nothing to renew. It stops working if the server's secret changes. To sign the phone out, use **Settings → About & disconnect**.

!!! note "Older servers"
    Sign-in renewal needs a JellyGlance server that supports it. Against an older server the app keeps the 12-hour session and warns you shortly before it ends.

Your role and permissions come from the server, so the app shows and allows the same things the web dashboard does for that account.

The app keeps the session token, any API key and the Jellyfin link token in its private storage on the phone, encrypted with a key held by Android's keystore.

## Several servers

Save more than one JellyGlance server under **Settings → Connection → Servers** and switch between them there. Each server keeps its own sign-in; the dashboard, widgets and alerts follow the server in use. Removing a server, signing out or disconnecting also deletes that server's saved sign-in from the phone.

## API keys

An API key is optional when you sign in. Add one under **Settings → Connection** for:

- home-screen widgets, the Quick Settings tile and background notifications, which keep working when the session has ended;
- servers that sign in with OIDC.

Create keys in the web dashboard under **Settings → API Keys** (needs the **API keys** permission). Pick the narrowest scope that does the job:

| Scope | What a key can do | Use it for |
| --- | --- | --- |
| Widgets | Read-only (`GET`/`HEAD`) access to the widget routes: `/api/widgets` and everything under it (such as `/api/widgets/stitched`), plus `/api/jellyfin/status`, `/api/item-glance` and the older `/api/ops-digest`, `/api/library-storage` and `/api/downloads/stitched`. | Home-screen widgets and the tile. The safest choice for a phone. |
| Widgets (write) | The same routes, plus the `POST` widget actions: `/api/widgets/sessions/stop`, `/api/widgets/sessions/pause`, `/api/widgets/downloads/pause`, `/api/widgets/requests/actions` and `/api/widgets/repair/refresh`. | Dashboard tools that also send changes to those routes. The app doesn't need it. |
| Full | Every route, with the Owner's permissions. Actions kept for the Owner or Admin role (stopping streams, approving requests) still need a signed-in account. | Only when you need the app without signing in, for example on an OIDC server. Treat it like the owner password. |

A key is not tied to a person. Anyone who has a **Full** key gets the Owner's permissions, whatever account they normally use, so prefer signing in and keep keys to the Widgets scopes where you can.

When the key itself is wrong or deleted, the server answers `401`. When the account or key isn't allowed to do something, it answers `403`, and the app shows a message instead.

## What each role sees

JellyGlance decides access on the server, by role and by permission. The app hides screens your account can't use, but the server's answer is what counts. Roles and their permissions are set in the web dashboard under **Users**; the defaults are below.

| Permission | Owner | Admin | Manager | Viewer | Household |
| --- | :---: | :---: | :---: | :---: | :---: |
| Dashboard | ✓ | ✓ | ✓ | ✓ | ✓ |
| Home | ✓ | ✓ | ✓ | ✓ | |
| My Glance | ✓ | ✓ | ✓ | ✓ | ✓ |
| Requests | ✓ | ✓ | ✓ | ✓ | ✓ |
| Downloads | ✓ | ✓ | ✓ | | |
| Repair | ✓ | ✓ | | | |
| Users | ✓ | ✓ | ✓ | | |
| Settings | ✓ | ✓ | | | |
| API keys | ✓ | ✓ | | | |

A **Disabled** account has no permissions; the server refuses its session and the app signs it out.

How the app's screens map to the server:

| In the app | Needs |
| --- | --- |
| Home, Activity, Statistics, title pages | Dashboard permission |
| Household numbers on Home (peak hours, disk runway, storage, last playback) and everyone's activity | Users permission, or the Owner or Admin role |
| Streams: see what's playing | Dashboard permission |
| Streams: stop a stream, stop all, send a message or message everyone | Owner or Admin role |
| My Glance | My Glance permission |
| Requests: discover, search and request | Requests permission |
| Requests: approve, decline, edit, retry, reported issues | Owner or Admin role |
| Statistics: missing episodes | Settings permission |
| Downloads: view | Dashboard permission |
| Downloads: pause, resume, remove | Downloads or Settings permission |
| Admin tab: tasks, backups, webhooks, integrations, logs | Settings permission |
| Admin tab: users and roles | Users permission |
| Admin tab: API keys | API keys permission |
| Admin tab: server management (Jellyfin devices, plugins, scheduled tasks) | Settings permission; some actions also need the Owner or Admin role |
| Refresh a title's metadata in Jellyfin | Owner or Admin role |

Custom roles work the same way: give a role a permission in **Users** and the matching screens open up for everyone with that role.

## Streams, statistics and Home

- **Stream controls.** Pause, resume and seek a stream, message everyone or stop all streams at once. Pausing goes through JellyGlance; seeking needs [Jellyfin linked](#link-jellyfin). Before stopping all streams, the app asks for your fingerprint, face or screen lock. On Android 11 and newer that check is tied to a key in the phone's secure hardware, so it can't be passed by faking the unlock.
- **Viewer profiles.** Open a viewer to see what they're watching now (with **Message**), their devices, what they watch most and their week.
- **Statistics.** **Calendar** shades each day by plays or watch time; tap a day to see what was played. **This week** compares plays, watch time and transcodes with last week and lists the top viewers and titles. Accounts with the Settings permission also get **Missing episodes**: series with gaps in their seasons, with a Sonarr search for the missing ones.
- **Health history** shows when the server was unreachable or failing checks, kept separately for each saved server.
- **Quick actions** on Home can be chosen with the pencil, and any Jellyfin scheduled task can be pinned there.
- **Search** remembers recent and saved searches, in search and in the request search.
- **Upcoming** can export every upcoming release to your calendar as one `.ics` file.
- **Offline mode.** When the server stops answering, Home, Streams, Requests and Upcoming keep showing the last data with "showing what JellyGlance said … ago", and the status says **Offline**.

## Notifications

Turn notifications on under **Settings → Notifications**. Each alert has its own switch:

| Alert | Who gets it |
| --- | --- |
| Server alerts: failing health checks, stalled downloads, open issues | Everyone |
| New streams: who is watching what, on which device, with the device's logo; several streams are grouped together | Everyone |
| Ready to watch: something you requested is in Jellyfin | Signed-in accounts |
| Low disk space, at a share you pick | Signed-in accounts |
| New episodes of the shows you follow | Everyone |
| Daily digest, at an hour you pick, and weekly recap | Everyone |
| New requests, with **Approve** and **Decline**, or **Approve all** when several are waiting | Owner and Admin |
| Transcodes: a stream starts converting video | Owner and Admin |

The newer alerts (transcodes, low disk space, new episodes, daily digest, weekly recap) are off until you turn them on. **Follow live** keeps a stream's progress in its notification.

**Quiet hours** make alerts arrive silently overnight; server problems and sign-in warnings still make a sound. **Alert history**, opened from the Activity screen, lists everything that came in, including what you approved, declined, stopped or messaged.

### How often the app checks

**Check every** under **Settings → Notifications** sets the background check: 15 minutes (the default), 30 minutes, 1 hour or 3 hours. Android doesn't run background checks more often than every 15 minutes. The checks use your session, and the API key when the session has ended, so adding a **Widgets** key keeps them going between sign-ins.

**Instant alerts** is an opt-in switch on the same page. It keeps a live connection to the server open, so new streams arrive within seconds and everything else, widgets included, is checked every minute. It uses more battery and shows a silent, permanent notification while it's on, and it starts again by itself after the phone restarts. For alerts while the phone is asleep, also set JellyGlance's battery use to **Unrestricted** in Android's app settings.

## Widgets

The app has ten home-screen widgets: **JellyGlance at a glance**, **Now playing**, **Pending requests** (with **Approve all**), **Server health**, **Server load** (bandwidth and transcodes), **Recently added**, **Upcoming**, **Downloads**, **Tonight** (what airs today and what was added since midnight) and **Storage** (free space and how long until full). Each one has a preview in Android's widget picker.

Choose a dark, light or Material You style under **Settings → Dashboard & widget → Widget style**. Widgets update with the background check, or every minute with Instant alerts on. Each widget has a refresh button. When the server stops answering, widgets say "Can't reach server since …" instead of showing old numbers as current.

The Quick Settings tile shows the number of streams and pending requests and updates the same way.

## Privacy and safety

- **App lock** (**Settings → Privacy & security**) asks for your fingerprint, face or screen lock when you open the app and after 5 minutes away.
- **Read-only mode**, on the same page, hides approve, stop, message and admin actions. The app refuses any change it would send to the server while it's on, whichever screen, widget or notification it comes from. Anyone holding the phone can turn it on; turning it off asks for the screen lock, using the same hardware-backed check on Android 11 and newer.
- **Share diagnostics** builds a report with a connection test, the state of each server route and recent errors, without keys or the server address.
- **Settings backup** (**Settings → About & disconnect**) saves your preferences and server address to a file and restores them later. It never includes keys or your sign-in.

## Link Jellyfin

Linking Jellyfin lets the app pause and resume streams and open a title in the Jellyfin app on the phone. Open **Settings** (or a title's menu), choose **Link Jellyfin**, enter the Jellyfin address and approve the Quick Connect code. The app keeps the Jellyfin token encrypted on the phone and uses it only to talk to Jellyfin.

## Troubleshooting

| What you see | Next check |
| --- | --- |
| "That address doesn't look like a JellyGlance server" | The address and base path. Open the same address in the phone's browser. |
| Asked to sign in again | The session wasn't renewed in time (for example the app wasn't opened and no background check ran for 7 days), the account was disabled, or the server's secret changed. Against an older server without sign-in renewal, the 12-hour session ended. Local-account sessions don't expire, so for them it's the account or the server's secret. Sign in again. |
| "Invalid API key" or "No API keys are configured" | The key was deleted or mistyped. Create a new one under **Settings → API Keys** and paste it into the app. |
| "You don't have permission for that" | Your role doesn't allow that action. An Owner can change it under **Users**. |
| Certificate error after turning on self-signed certificates | The server's certificate changed. Turn the option off and on again to trust the new one. |
| Widgets show old data | Background work is limited by Android battery settings. Allow the app to run in the background, tap the widget's refresh button, or turn on **Instant alerts**. |
| Widget says "Can't reach server since …" | The server stopped answering. Check the address and the phone's network; the widget recovers at the next successful check. |

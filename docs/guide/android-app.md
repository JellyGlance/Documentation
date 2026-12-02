# Android app

**JellyGlance Companion** is the official Android app for JellyGlance. It shows the same server as the web dashboard: what's playing, statistics, requests, downloads, health and, for administrators, the server tools. It adds home-screen widgets, a Quick Settings tile and notifications.

The app talks only to your JellyGlance server (and, if you link it, your Jellyfin server). Nothing goes through a third-party service.

## Install

1. Download `JellyGlance-Companion-vX.Y.Z.apk` from [Companion-App releases](https://github.com/JellyGlance/Companion-App/releases) on the phone.
2. Open it and allow installs from that source when Android asks.
3. Enter your JellyGlance address, the same one you open in a browser, then sign in.

The app checks for new releases once a day and when Home opens. It downloads the APK, checks it against the release's `.sha256` file and hands it to Android's installer. **Settings → About → App updates** has **Check now** and the automatic-check switch.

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

Signing in gives the app a JellyGlance session, the same kind of token the web dashboard uses. It lasts 12 hours; after that the app asks you to sign in again. Your role and permissions come from the server, so the app shows and allows the same things the web dashboard does for that account.

The app keeps the session token, any API key and the Jellyfin link token in its private storage on the phone, encrypted with a key held by Android's keystore.

## API keys

An API key is optional when you sign in. Add one under **Settings → Connection** for:

- home-screen widgets, the Quick Settings tile and background notifications, which keep working when the session has ended;
- servers that sign in with OIDC.

Create keys in the web dashboard under **Settings → API Keys** (needs the **API keys** permission). Pick the narrowest scope that does the job:

| Scope | What a key can do | Use it for |
| --- | --- | --- |
| Widgets | Read-only (`GET`) access to the widget routes: `/api/widgets`, `/api/ops-digest`, `/api/library-storage`, `/api/jellyfin/status`, `/api/item-glance` and `/api/downloads/stitched`. | Home-screen widgets and the tile. The safest choice for a phone. |
| Widgets (write) | The same routes, plus `POST` on them. | Dashboard tools that also send changes to those routes. The app doesn't need it. |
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
| Streams: stop a stream or send a message | Owner or Admin role |
| My Glance | My Glance permission |
| Requests: discover, search and request | Requests permission |
| Requests: approve, decline, edit, retry, reported issues | Owner or Admin role |
| Downloads: view | Dashboard permission |
| Downloads: pause, resume, remove | Downloads or Settings permission |
| Admin tab: tasks, backups, webhooks, integrations, logs | Settings permission |
| Admin tab: users and roles | Users permission |
| Admin tab: API keys | API keys permission |
| Admin tab: server management (Jellyfin devices, plugins, scheduled tasks) | Settings permission; some actions also need the Owner or Admin role |
| Refresh a title's metadata in Jellyfin | Owner or Admin role |

Custom roles work the same way: give a role a permission in **Users** and the matching screens open up for everyone with that role.

## Notifications and widgets

Turn notifications on under **Settings → Notifications**. Server alerts (failing health checks, stalled downloads, open issues), new streams and "your request is available" are available to everyone; new request alerts with **Approve** and **Decline** are for Owner and Admin accounts.

Notifications, home-screen widgets and the Quick Settings tile are refreshed in the background, every 15 minutes or more as Android allows. They use your session, and the API key when the session has ended, so adding a **Widgets** key keeps them going between sign-ins.

## Link Jellyfin

Linking Jellyfin lets the app pause and resume streams and open a title in the Jellyfin app on the phone. Open **Settings** (or a title's menu), choose **Link Jellyfin**, enter the Jellyfin address and approve the Quick Connect code. The app keeps the Jellyfin token encrypted on the phone and uses it only to talk to Jellyfin.

## Troubleshooting

| What you see | Next check |
| --- | --- |
| "That address doesn't look like a JellyGlance server" | The address and base path. Open the same address in the phone's browser. |
| Asked to sign in again | The 12-hour session ended, the account was disabled, or the server's secret changed. Sign in again. |
| "Invalid API key" or "No API keys are configured" | The key was deleted or mistyped. Create a new one under **Settings → API Keys** and paste it into the app. |
| "You don't have permission for that" | Your role doesn't allow that action. An Owner can change it under **Users**. |
| Certificate error after turning on self-signed certificates | The server's certificate changed. Turn the option off and on again to trust the new one. |
| Widgets show old data | Background work is limited by Android battery settings. Allow the app to run in the background. |

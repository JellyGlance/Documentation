# ![JellyGlance](../project-logo.png){ .page-brand } Dashboard and kiosk

Arrange Home around the information you use most: playback, recent media, requests, downloads, and operational alerts.

## Find your way around

<div class="annotated-screen" markdown>

![JellyGlance Home: sidebar on the left, edit controls at the top right, active sessions above library totals and operational alerts.](../screenshots/home.png)

<a class="screen-marker marker-navigation" href="#navigation" aria-label="1: Sidebar navigation">1</a>
<a class="screen-marker marker-editor" href="#edit-widgets" aria-label="2: Edit widgets">2</a>
<a class="screen-marker marker-sessions" href="#playback" aria-label="3: Active playback">3</a>
<a class="screen-marker marker-alerts" href="#alerts" aria-label="4: Operational alerts">4</a>

</div>

The numbered markers link to the explanations below. Screenshots show an example installation; counts, widgets, and available pages depend on your configuration.

### 1. Sidebar navigation {#navigation}

The sidebar opens library, activity, user, and operational pages. Integration-specific pages appear when configured, and role permissions affect what each user can access. Household users use My Glance rather than admin Home.

#### My Glance {#my-glance}

My Glance is each person's own page. Each person with My Glance access can link their Letterboxd profile on the **Letterboxd** card there to see their diary and friends' reviews. Once linked, the **Friends are watching** rail lists films the people they follow logged in the last 30 days that are already in the library, leaving out films they logged themselves. See [Letterboxd](../integrations/letterboxd.md).

### 2. Edit Home {#edit-widgets}

Select **Edit Home** at the top right of Home. An **Editing Home** bar appears and each widget gets a grip, a size control and a hide button.

1. Drag a widget by its grip to move it (long-press on touch screens, or focus the grip and use Space and the arrow keys). Pull the corner to resize it.
2. Hide a widget with its hide button; a short **Undo** prompt appears in case you change your mind.
3. Select **Add widget** to open a list of every hidden widget, grouped (Right now, Stats, Library, and so on) and searchable. Select **Add** next to the one you want. Widgets that need an app you have not connected show **Connect … first** instead.
4. Select **Options** to choose a **Preset**, **Pin top** one section, set **Density** to **Comfortable** or **Compact**, pick a **Theme** (Default, Darker, Neon, High contrast or Wall display), and **Export** a copy of your layout before making substantial changes.
5. **Undo** reverses the last change, **Reset** goes back to the default layout, and **Done** leaves editing.

Edits set the preset to Custom and are saved to browser local storage. Do not assume layouts automatically follow you to another browser or survive clearing site data. User and kiosk layouts use separate storage contexts.

#### App health, Now listening, Collections and Space you could free {#new-widgets}

These four widgets start hidden, so an existing layout does not change when you update. Add them from **Edit Home → Add widget**. They are not shown to accounts that only see their own activity.

| Widget | What it shows |
| --- | --- |
| **App health** | One status light for Jellyfin and each connected app, with a count such as "All 6 up" or "1 of 6 down". Apps that are down are listed with their error and how long ago they failed; hover a light for its version and last failure. It rechecks every 5 minutes, or use the refresh button. |
| **Now listening** | Who is listening on Audiobookshelf right now, with progress and time left, and the newest books and podcasts under **Newly added**. Needs [Audiobookshelf](../integrations/audiobookshelf.md) connected; listeners only appear when JellyGlance uses an Audiobookshelf admin API token. |
| **Collections** | Each auto collection with its poster, number of titles, library and schedule (Daily, Weekly, Manual or Preview only), and when it last refreshed or whether the last run failed. **Manage** opens the Collections tab. |
| **Space you could free** | A total of the space taken by extra copies of duplicated movies plus whatever your cleanup rules match right now, with a line for **Duplicate copies** and one per rule (marked dry run or off where that applies). **Recount** counts again. Nothing is deleted from this widget. |

### 3. Active playback {#playback}

The sessions area shows what Jellyfin reports as currently playing, including client, device, delivery method, progress, and transcode information. Use it to inspect a live stream; use Activity for past playback.

#### Session wall {#session-wall}

Use the toggles beside the **Active Sessions** heading to change the layout. On Home you can pick **Auto**, **Cards**, **Wall**, **List** or **Bandwidth**, and **Simple** or **Detailed** for how much each card shows; other pages offer **Cards** and **Wall**. Wall shows a compact tile per stream with who is watching, the poster, progress, device, and whether it is direct playing or transcoding. The choice is remembered in this browser. When nobody is playing, the section is hidden and reappears as soon as playback starts.

#### Stop a stream with a message {#stop-with-message}

Owners and Admins can stop a stream and tell the viewer why:

1. Select a session card (in the Cards layout) to open its details.
2. Select **Stop with message**.
3. Pick a **Reason** (Server maintenance, Too many streams, Please use direct play, Account sharing) or choose **Custom message**, and edit the text if you like.
4. Select **Confirm and stop**.

The viewer's Jellyfin app shows the message with the heading "JellyGlance", and the stream stops 5 seconds later. **Stop playback** next to it stops the stream straight away without a message, and **Message** sends a message without stopping anything. These buttons do not appear on the kiosk display or for other roles. Stops are recorded in the audit log.

#### Why is this transcoding? {#transcode-explainer}

Admins see a chip on each transcoding stream, such as **Transcode: Subtitle burn-in** or **Remux: Container**. Tap it for a plain-English reason (HEVC to H.264, audio codec, bitrate over the limit, HDR tone-mapping, image subtitles being burned in, resolution caps or direct play turned off) and a fix hint for that device, for example enabling HEVC in Infuse or Android TV, raising the max streaming bitrate, or switching to SRT subtitles. Remuxes and audio-only transcodes are labelled separately from full video transcodes.

#### Heads-up before removing something being watched {#watching-lock}

Removing a download, re-grabbing a new copy or purging an item checks Active Sessions first. If someone is playing that title, JellyGlance shows who and on which device, and you can cancel or carry on anyway. This is a soft lock: it warns, it does not block.

### 4. Operational alerts {#alerts}

The operations area brings attention to pending requests, health checks, and backup age. The editor exposes alert thresholds such as backup days, pending requests, missing posters, stream cap, and transcode cap. **Restore alerts** clears dismissed-alert preferences.

## Calendar {#calendar}

**Open:** Calendar in the sidebar

Calendar collects upcoming releases from Sonarr, Radarr, Lidarr and Readarr, and what has just arrived in Audiobookshelf. The header counts releases **This week**, **Upcoming** and **Missing** (monitored, past their date and not downloaded).

- **Month** shows a month grid; use the arrows and **Today** to move between months. **Agenda** lists the next 45 days in order.
- Filter by type: **All**, **TV**, **Movies**, **Music**, **Books** or **Audio** (audiobooks and podcasts). Only the types you have releases for are shown. With more than one instance of the same app, or instances with tags, a list lets you pick one instance or a tag.
- **Hide downloaded** leaves out anything that already has a file.
- Calendar remembers whether you last used Month or Agenda. **Save as default** makes it open with the current view, filters and **Hide downloaded**; **Reset** goes back to your saved default and **Clear** removes it. These choices are kept in this browser.
- Movies appear on each of their release dates: **In cinemas**, **Digital release** and **Physical release**. A cinema date that passes without a file is not counted as missing; the movie only shows as missing once it is out on digital or physical.
- Audiobookshelf books show as **Added** and podcast episodes as **New episode**.
- Posters from Sonarr, Radarr, Lidarr and Readarr load through JellyGlance when the app has no public artwork link, so they appear even if your browser cannot reach the app. The app's API key stays on the server.

Select **Sync now** to fetch the latest releases, or **Arr apps** to change the connected apps.

### Subscribe from a calendar app {#calendar-subscribe}

Select **Subscribe** to open **Subscribe & daily digest**. Managing it needs the Settings permission.

1. Under **Calendar app subscription**, select **Create calendar link**. JellyGlance makes a private link of the form `https://glance.example.com/calendar-feed/<token>.ics`.
2. Select **Copy** and add the link to your calendar app. In Google Calendar use **Other calendars → From URL**; in Apple Calendar use **File → New Calendar Subscription**. Outlook also works.
3. Calendar apps refresh the feed about every hour.

The token in the link is the only thing protecting it: anyone with the link can see your release list, so keep it private. **Reset link** makes a new link and stops the old one working; **Turn off** removes the link. If you subscribe from outside your network, use your public JellyGlance address (see [reverse proxy](../operations/reverse-proxy.md)).

### Airing today digest {#calendar-digest}

In the same dialog, **Daily "airing today" message** sends a list of what is due today to your webhooks once a day.

1. Under **Settings → Webhooks**, subscribe a webhook to the **Airing today digest** event. The digest goes to every webhook subscribed to it.
2. Back in **Subscribe & daily digest**, turn on **Send the daily digest** and choose the hour in **Send at** (server time; 08:00 by default).
3. Leave **Include missing episodes and movies** on to add monitored releases from the last week that still have no file.
4. Select **Send one now** to check the message arrives.

See [notifications](../operations/notifications.md) for setting up webhooks.

## Kiosk display

Use `/home/kiosk` on your JellyGlance application hostname, for example:

```text
https://glance.example.com/home/kiosk
```

1. Sign in on the display device with an account allowed to access the intended dashboard.
2. Configure kiosk options under **Settings → Kiosk**, then open the kiosk route.
3. Check the layout at the screen's actual resolution and browser zoom.
4. Show only the widgets and playback details appropriate for people who can see the display.
5. Leave a live session running briefly to confirm the display continues to update.

![Kiosk settings showing display customization options](../screenshots/settings-kiosk.png)

*Kiosk settings control the display experience. Kiosk mode is not a public authentication bypass.*

The Home implementation uses longer refresh intervals in kiosk mode, so some operational data updates less frequently than on normal Home. Browser sleeping, display power saving, and disconnected WebSockets can also delay updates.

## Common adjustments

| Goal | Adjustment |
| --- | --- |
| Less scrolling on a desktop | Compact density, hide unused sections, and pin the most useful section |
| A readable wall display | Wall display or High contrast theme, fewer widgets, and readable browser zoom |
| Keep personal activity private | Review Active Sessions privacy and user visibility options in Settings |
| Recover a changed layout | Reapply a preset; keep an exported copy before experimenting |
| Missing integration widget | Configure the service, check permissions, then review visibility in the editor |

See [screenshots](screenshots.md) for other pages and [troubleshooting](troubleshooting.md) for stale or missing data.

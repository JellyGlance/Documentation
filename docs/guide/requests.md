# ![JellyGlance](../project-logo.png){ .page-brand } Requests

The Requests page is where people ask for new movies and shows and where admins approve them. It works on top of [Jellyseerr or Overseerr](../integrations/jellyseerr.md): requests are filed in Seerr, and JellyGlance adds browsing, download progress, a calendar, stats and bulk actions around them.

**Open:** Requests

The page has tabs for **Queue**, **Discover**, **Calendar**, **Stats** and **Ask**. Admins also get **Issues**.

!!! note "Seerr is required"
    Connect Jellyseerr or Overseerr under **Settings → Integrations → Seerr Apps** first. Without it, Discover shows **Nothing to browse yet.** and the queue stays empty.

## Who can request and approve {#permissions}

| Role | Can do |
| --- | --- |
| Everyone signed in | Search, browse Discover, request titles, watch trailers, and see their own requests in the queue, calendar and stats |
| Owner and Admin | See everyone's requests and filter by user, approve, decline, edit and retry requests, use bulk actions, manage **Issues**, and set **Rules** |

- Requests count against any limits set under **Rules → Limit how much people can request**. When someone reaches their limit, the request button tells them when their next one frees up. Their allowance shows in the toolbar.
- By default Seerr sees every JellyGlance request as coming from the admin and approves it straight away. Turn on **File requests in Seerr under each person's own account** in **Rules** to have Seerr use each person's own approval settings and show them as the requester.
- **Auto-approve everyone** approves new requests straight away unless a person is set to **Never** under **Per person**. Admins are always auto-approved.

## Queue {#queue}

**Open:** Requests → Queue

The four tiles at the top, **Pending approval**, **In progress**, **Available** and **Needs attention**, filter the list when selected. Search the queue (press **/** to jump to the search box), sort it, or narrow it to movies or TV.

- Switch between **Card view** and **List view** with the toggle at the top right. Cards are the default, and your choice is remembered in this browser.
- Admins can select **Approve all pending (N)** when anything is waiting.
- Open a request to see its details, where it was sent, and **Trailer** when Seerr has one.

### Live download progress {#download-progress}

Approved requests that are downloading show a progress bar with the percentage and time left, on both rows and cards. Hover the bar for the source, download client, speed and episodes. Queued, paused, stalled, importing and failed downloads are labelled.

Progress comes from the Sonarr and Radarr queues, and from qBittorrent through the [download client](../integrations/download-clients.md) integration. When the Arr apps are not connected to JellyGlance, Seerr's own download status is used instead. Bars refresh every 15 seconds while the queue is open.

### Bulk approve, decline or retry {#bulk}

Admins only.

1. Select **Select** in the toolbar. Only requests that are pending or failed can be picked.
2. Tick the requests you want, or select **All (N)**.
3. Choose **Approve**, **Decline** or **Retry**. Each button shows how many of the selected requests it applies to: approve and decline apply to pending ones, retry to failed ones.
4. Check the list of titles in the dialog and confirm. The result is shown per request, for example "3 approved" or "2 approved, 1 failed".

Retry first asks Sonarr or Radarr to grab the title again, then retries it in Seerr. Select **Done** to leave selection mode.

## Discover {#discover}

**Open:** Requests → Discover

Discover shows what Seerr suggests as shelves of posters: **Recommended for you**, **Just released movies** and **Just released TV** come first, followed by the rows you have turned on in Seerr's own discover settings, such as **Trending**, **Popular movies**, **Upcoming TV**, genres, studios and networks.

- Select **See all** on a shelf to open it as a full grid. Use **More** to load further titles and **Back** to return to the shelves.
- Each poster shows whether it is **In library**, **Partial**, **Pending**, **Processing** or **Blocklisted**.
- Select the play button on a poster to watch its trailer. Trailers come from Seerr and play from YouTube's privacy-enhanced (no-cookie) player. A title without one shows **No trailer**.
- Open a poster to request it, then choose where it goes and confirm.

## Calendar {#calendar}

**Open:** Requests → Calendar

Lists requested titles arriving over the next seven days, grouped by day. Use the arrows to move a week back or forward.

Dates are merged from Seerr (release dates, premieres and the next episode to air) and from Sonarr and Radarr when they are connected. Only titles somebody has requested appear; for everything else, use the main [Calendar](dashboard.md#calendar). The sources used are listed at the bottom, along with any that could not be reached.

## Stats {#stats}

**Open:** Requests → Stats

Pick **7 days**, **30 days**, **90 days** or **All time** to see:

| Figure | Meaning |
| --- | --- |
| Average time to fulfil | From request to available, with the median |
| Success rate | Share of finished requests that reached the library, with the failed count |
| Busiest requester | Who asked the most, with their share |
| Requests | Total in the window, split into movies and TV |

Below them are **Most requested genres** and **Who requests the most**. Admins see the whole household; everyone else sees figures for their own requests.

## Ask Blobbo {#ask}

**Open:** Requests → Ask

Ask about the queue in plain words, or tap a starter such as **What's stuck?**, **Any pending requests?** or **Request stats**.

| Ask about | Blobbo answers with |
| --- | --- |
| What is stuck | Failed requests, stalled or failed downloads, and approved requests still not in the library after two days |
| What is pending | Requests waiting for approval |
| How things are going | The Stats figures for the last 30 days |
| A title | The matching request, or search results you can open and request |

Blobbo matches keywords against your request data, so keep questions short. It never files a request by itself: open a suggested title to choose where it goes and confirm. Questions that are not about requests go to the regular [Blobbo](blobbo.md) helper.

## Rules and smart routing {#rules}

Admins only. **Open:** Requests → **Rules**

- **Limit how much people can request** sets how many movies and TV shows each person can request every so many days. **Admins have no limit** exempts admins.
- **Per person** overrides the limit and auto-approve setting (**Always** or **Never**) for one person.
- **Smart routing** rules run top to bottom and the first match decides. Match on type, people and genres; **Approve** sends the request straight on to Sonarr or Radarr, and **Hold** keeps it waiting for an admin. **Send to** picks which Sonarr or Radarr instance and root folder gets the request. See [More than one instance](../integrations/sonarr.md#multiple-instances) for setting up several Sonarrs or Radarrs.
- **Routing log** records where each request was sent and why.

A server or folder picked by hand on the request form still wins over a routing rule.

!!! tip "Letterboxd watchlists"
    Titles requested from a linked [Letterboxd](../integrations/letterboxd.md) watchlist go through the same rules as any other request.

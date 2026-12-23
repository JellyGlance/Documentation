# ![JellyGlance](../project-logo.png){ .page-brand } Collections and cleanup

Admin tools under **Server** that build collections in your media server, find space to reclaim, and remove stale titles on your terms. All of them need an admin account with the settings permission.

Nothing on these tabs changes your media server until you turn writing or live actions on and confirm.

## Auto collections {#auto-collections}

**Open:** Server → Collections

A builder makes a list of titles, matches it against one library, and can then create or update a collection of the same name in Jellyfin or Emby.

| Builder | What goes in | Needs |
| --- | --- | --- |
| **Recently added** | The newest titles in the library | Nothing extra |
| **Trending (TMDB)** | What is trending on TMDB this week or today | TMDB key |
| **Oscar winners** | Best Picture winners from a TMDB list | TMDB key |
| **IMDb Top 250** | The IMDb Top 250 from a TMDB list, falling back to TMDB top rated | TMDB key |
| **Franchise (TMDB collections)** | Every part you own of the TMDB collections you pick, such as Star Wars | TMDB key |
| **Trakt list** | Any public Trakt list or watchlist | Trakt Client ID |
| **Letterboxd list** | Any public Letterboxd list or watchlist, matched by title and year | Nothing extra |

### Build one {#build-collection}

1. Select **New builder**, choose the builder type, give it a **Collection name** and pick the **Library**. Set **Maximum titles** if you want a cap.
2. Select **Save builder**. New builders are always preview only.
3. Check the **Collection preview**: the titles from your library that match, how many are on the source list, and a **not in your library** link listing the titles you do not have.
4. To write it, turn on **Allow writing this collection to your media server**, then select **Apply to media server** and confirm.

Applying creates the collection, or, if a collection with that name already exists, adds and removes titles so it matches the preview. No media files are changed. Each run is noted under the builder as **Last applied**.

!!! warning "Existing collections are brought in line"
    If you name a builder after a collection you made by hand, applying removes any titles that are not in the preview. Use a new name to keep a hand-made collection as it is.

Deleting a builder does not delete a collection it already created.

### TMDB key {#tmdb-key}

Trending, Oscar winners, IMDb Top 250 and Franchise builders need a TMDB API key or read access token. Add it under **Settings → Integrations → Metadata → TMDB**. JellyGlance checks the key with TMDB before saving it.

A key saved there wins. If none is saved, JellyGlance uses `TMDB_API_KEY` from the environment, and the field shows **Using TMDB_API_KEY** with the last four characters. Paste a key to override it. Without either, those builder types are marked **needs TMDB key** and **Recently added** still works.

The Trakt Client ID lives on the same **Metadata** tab and is shared with the Trakt history import.

### Refresh schedule {#collection-schedule}

Once writing is allowed, set **Refresh automatically** to **Every day** or **Every week**. **Off — only when I click Apply** is the default.

JellyGlance checks for due builders every 10 minutes and re-applies a builder once a day or a week has passed since its last run. Scheduled refreshes apply without asking, using the same preview rules. They do not run while `JG_DISABLE_SERVER_AUTOMATION=1` or `JG_DISABLE_SCHEDULED_TASKS=1` is set.

### Collection poster {#collection-poster}

**Give the collection its own poster** sets a collage of the first four titles with the collection name each time the builder is applied. **Preview poster** shows it first. When this is left at its default, a poster is only set on collections JellyGlance creates, never on an existing one.

### Poster overlays {#poster-overlays}

Below the builders, **Poster overlays** draws badges for 4K, 1080p, HDR, Dolby Vision, Atmos, DTS, 5.1 and rating on the real posters of a library.

1. Pick the **Library** and select **Render preview**.
2. Select the posters you want, or **Select all**.
3. Select **Apply badges (N)** and confirm.

The current posters are saved before they are replaced, so badges never stack when you apply again. **Restore all originals (N)** puts back every poster JellyGlance changed.

!!! note "Server automation switch"
    With `JG_DISABLE_SERVER_AUTOMATION=1`, you can preview collections and overlays, but nothing is written to your media server.

## Cleanup rules {#cleanup-rules}

**Open:** Server → Cleanup

A cleanup rule matches stale titles in one library, then tags them, adds them to a **Leaving soon** collection, unmonitors them in Sonarr or Radarr, and, only if you ask for it, deletes them through the Arr with their files.

### Start from a default rule {#cleanup-presets}

Under **Default rules**, pick one or more ready-made rules and select **Add N rules**. Rules with the same name as an existing one are skipped.

| Default rule | Matches |
| --- | --- |
| Unwatched movies older than a year | Added over a year ago, not played in the last year |
| Movies no one started in 6 months | Added over six months ago, not played in six months |
| Large unwatched movies (40 GB+) | Over 40 GB and not played for six months |
| Low-rated movies nobody watched | Rated below 5.0 and unplayed for 90 days |
| Movies everyone has watched | Every user has seen it and nobody has rewatched it in 60 days |
| TV shows untouched for two years | Added over a year ago, no plays in two years |
| Large unwatched TV shows (100 GB+) | Over 100 GB and not played for a year |

Default rules tag items `leaving-soon`, add them to **Leaving soon** with a 14-day countdown, and unmonitor them. None of them delete.

To build your own, fill in the form: **Unwatched for days**, **Watched by** (**Every user** or **All active users**, meaning anyone active in the last 90 days), **Added more than days ago**, **Size above (GB)** and **Rating below**. Then choose the actions: **Tag first**, **Add to Leaving soon** with a **Leaving soon countdown (days)**, **Then unmonitor in Sonarr or Radarr** and **Then delete through the Arr, with files**.

### What keeps cleanup safe {#cleanup-safety}

- **Off and in dry run by default.** Every new rule, whether added from the defaults or built by hand, is saved disabled and in dry run.
- **Preview first.** Selecting a rule shows its matches with their type, size and rating, and the total space, before anything runs.
- **Favourites and in-progress titles are always protected.** Anything a user has marked as a favourite, or is part-way through (any episode of a series counts), is left out of the matches and listed under **Protected** with the reason.
- **Live runs stop if protection cannot be checked.** If JellyGlance cannot reach your media server to check favourites and in-progress items, the preview says so and a live run is refused before it touches anything.
- **Two confirmations for live changes.** **Enable rule** turns the rule on; **Allow live actions** takes it out of dry run and asks you to confirm, naming the number of items and the space involved. **Run cleanup** asks once more. **Return to dry run** switches it back.
- **Per-rule exclusions.** Select **Exclude** next to a match, with an optional reason, to keep that title out of the rule for good. Remove the exclusion to let it match again.
- **Run history.** Every run, dry or live, is listed under **Run history** with its status, match count, size and a note. A failed step for one title skips the later steps for that title and the run carries on with the rest.
- **Server automation switch.** With `JG_DISABLE_SERVER_AUTOMATION=1`, you can still preview and dry run, but live tag, collection, unmonitor and delete actions stay blocked.

Rules only run when you select **Run dry-run** or **Run cleanup**. There is no schedule, and the Leaving soon countdown does not delete anything when it runs out.

!!! warning "Deletes are permanent"
    **Then delete through the Arr, with files** asks Sonarr or Radarr to remove the title and delete its files from disk. Run the rule as a dry run first and check the matches.

### Warn people before titles go {#leaving-soon}

When a live run adds titles to Leaving soon, JellyGlance sends the **Leaving soon** webhook event with the list and the countdown, for example to Discord. Turn the event on for a webhook under **Settings → Webhooks**. See [Notifications and webhooks](../operations/notifications.md).

## Duplicates and upgrades {#duplicates-upgrades}

### Duplicates {#duplicates}

**Open:** Server → Duplicates

Finds movies stored more than once, matched by title, year and length, across or within your libraries. Each group shows every copy with its video, audio and size, and how much space the extra copies use. The best copy, ranked by resolution, then HDR, then audio channels, then size, is starred.

Select **Delete this copy** on any other copy to delete it from your media server and from disk after a confirmation. The best copy can never be deleted. If Radarr manages that copy, unmonitor it there first or it may download it again.

The **Possible duplicate** hint on the Libraries page points to the same movies; see [Storage by library](libraries.md#storage-by-library).

### Upgrades {#upgrades}

**Open:** Server → Upgrades

Lists movies below the resolution you choose under **At least**, or without surround sound. Pick some and select **Search in Radarr (N)**. Radarr only replaces a file when it finds a release your quality profile prefers.

Turn on **Search a few every night** to have JellyGlance ask Radarr to search for a handful of the lowest-quality movies each night (10 by default, up to 50). Titles searched in the last 60 days are skipped, so the whole list is worked through over time. It is off until you turn it on.

## Space you could free {#space-to-free}

The **Space you could free** Home widget adds up the extra copies from [Duplicates](#duplicates) and whatever your [cleanup rules](#cleanup-rules) match right now, with a line for **Duplicate copies** and one per rule, marked dry run or off where that applies. A file that is both a duplicate and a rule match, or matches several rules, is counted once. Protected titles are not counted.

Add it from **Edit Home → Add widget**; see [New widgets](dashboard.md#new-widgets). **Recount** counts again. Nothing is deleted from the widget. The **Collections** widget, from the same list, shows each auto collection with its size, schedule and last refresh.

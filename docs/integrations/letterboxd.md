# ![Letterboxd](../project-logo.png){ .page-brand } Letterboxd

Bring each person's Letterboxd diary, their friends' reviews, and the household's ratings into JellyGlance. Each person links their own profile; there is nothing for an admin to set up.

JellyGlance reads public Letterboxd pages only. Letterboxd's API is invite-only, so JellyGlance never signs in to Letterboxd and never posts to anyone's account.

## Before you begin

- The Letterboxd profile must be public.
- You need access to **My Glance**.
- To use watchlist requests, your account must be allowed to make requests, and [Jellyseerr or Overseerr](jellyseerr.md) must be connected.

## Link your profile

1. Open **My Glance** and find the **Letterboxd** card.
2. Enter your **Letterboxd username or profile link**. A username, `@username`, or the profile URL all work.
3. Choose your options:
    - **Show reviews from people I follow** reads the diaries of up to 50 people you follow.
    - **Request films on my Letterboxd watchlist that are not in the library** files requests for you. See [watchlist requests](#watchlist-requests).
4. Select **Link Letterboxd**. JellyGlance checks that the profile exists and is public, then shows **Linked to** your username.

Use **Change** to edit the options, **Sync now** to refresh straight away, or **Unlink** to remove the link.

## What you see

- **My Glance**: your diary with stars, likes, rewatches, and reviews; **Your friends on Letterboxd** with their latest reviews; and what was requested from your watchlist.
- **Friends are watching** on My Glance: films the people you follow logged in the last 30 days that are already in the library, one card per film with the friend count, average rating, and names. Films you logged yourself are left out.
- **Film pages**: the **On Letterboxd** section on the Overview tab shows what you, the rest of the household, and your friends logged and wrote about the film, with the household average.
- **Home**: the optional **Letterboxd this week** widget lists what the household logged. Add it with **Edit widgets**; it is hidden until added.

Films are matched to the library by title and year, allowing a year either side, and by TMDB ID when the feed includes one.

## Sync schedule

| What | How often |
| --- | --- |
| Your diary (public RSS feed, latest 50 entries) | Every hour |
| Who you follow | Every 24 hours |
| Your friends' diaries | Every 6 hours |
| Your watchlist, when requests are on | Every 6 hours |

**Sync now** runs everything at once. The card shows when the diary last synced, or **Last sync failed** with the reason.

!!! note "Automation switched off"
    Background sync does not run when `JG_DISABLE_SERVER_AUTOMATION=1` is set. **Sync now** still works.

## Watchlist requests {#watchlist-requests}

Films on your watchlist that are not in the library are looked up in Seerr and requested for you, the same way as from the Requests page. Your quota, [smart routing](../guide/server-tools.md#smart-routing) rules, holds, and auto-approval all apply.

- At most five films are requested per run.
- Each film is tried once. A film over your request limit is tried again later.
- **From your watchlist** on the card shows each film's result: **Requested**, **Over your request limit; will try again**, **Not found in the request app**, **Request failed**, or **Skipped**.

If your account cannot make requests, the option is off and the card says so.

## Export your history for Letterboxd {#export}

**Export my history for Letterboxd** on the My Glance card downloads a CSV of the films you watched in Jellyfin, in Letterboxd's import format (`Title, Year, WatchedDate, Rewatch`). There is one row per day a film was watched for at least half its length.

Upload the file at [letterboxd.com/import](https://letterboxd.com/import/). Local JellyGlance accounts have no Jellyfin history to export.

## Storage

Linked profiles are kept in JellyGlance settings and are included in settings files. Diary entries, follows, and watchlist results are stored in `jg_letterboxd_*` tables that JellyGlance creates when first needed.

See [History imports](imports.md) to bring older watch history into JellyGlance.

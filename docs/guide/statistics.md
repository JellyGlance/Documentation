# ![JellyGlance](../project-logo.png){ .page-brand } Statistics and insights

Statistics and Insights show how your household watches: when, what and on which devices.

## Compare with the previous period {#compare-periods}

**Open:** Statistics → Overview

Comparison is always on; there is nothing to turn on. Pick the window at the top of the page (**7**, **30** or **90**, or type a number of days and select **Apply**), and three tiles compare it with the period of the same length just before it:

| Tile | What is compared |
| --- | --- |
| **Total plays** | Percentage change in plays, for example "+12% vs previous 30 days". If the previous period had no plays, it shows that period's count instead. |
| **Direct play** | Change in the share of plays that direct played, in percentage points ("pts"). |
| **Transcode** | Change in the share of plays that transcoded, in percentage points. |

**Total plays** also has a small trend line of the last 12 periods of the same length, oldest on the left. Hover a point for that period's plays.

Total plays counts every play in the window. Earlier versions added up only the top movies and shows, so the number may be higher than it used to be.

## Watching heat map {#heat-map}

**Open:** Statistics → Count or Duration

The page opens with a heat map of plays by day of the week and hour of the day, in your server's time zone.

- Hover or tap a square for plays and watch time in that hour.
- The busiest slot, day and hour are shown at a glance.
- Filter by library. Admins can pick a single user; everyone else sees only their own viewing.

## Taste map {#taste-map}

**Open:** Insights → Taste map

Shows what each person watches by genre and decade, with their most watched titles.

- Admins also get a household view: a match grid showing how closely tastes line up, shared genres, and titles more than one person has watched.
- Everyone else sees their own map.

## Wrapped recaps {#wrapped}

**Open:** Insights → Recap

Schedule a weekly or monthly Wrapped for any user, with top shows, hours watched and the busiest day.

1. Pick the user and choose **Weekly** or **Monthly**.
2. Choose delivery by email or to one of your webhooks. The recap card is attached.
3. Save. Recaps go out as soon as each week or month finishes.

Users can set up email delivery of their own recap. **Send now** resends the last finished period.

## Device profiles {#device-profiles}

**Open:** Insights → Devices (admins only)

Every TV, phone, browser and cast device gets its own card:

- direct play versus transcode rate and typical bitrate
- apps and versions it runs, who uses it and when it was last seen
- for devices that transcode, the top reasons with a fix hint for that device

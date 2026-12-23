# ![Newsletter](../icons/brands/email-outline.svg){ .page-brand } Newsletter and SMTP

Send a house digest, or a per-user email of continue watching, requests, and recently added titles.

## Before you begin

- Jellyfin is connected and the first sync has finished, so the digest has library data to include.
- You can sign in to JellyGlance with permission to manage settings.
- You have SMTP credentials from your mail provider: host, port, username, and password.

## Configure SMTP

1. Open **Settings → Newsletter**.
2. Open the **Shared SMTP** tab.
3. Enter the SMTP host, port, username, and password.
4. Set the sender name and sender email.
5. Turn on **Use implicit TLS** when the provider uses SMTPS (often port `465`). Leave it off for STARTTLS on port `587`.
6. Leave **Verify TLS certificates** on unless the provider uses a private certificate you have decided to trust.
7. Save, then send a test message to an address you can read.

## Build a digest

The Newsletter page has six tabs: **Campaigns**, **Shared SMTP**, **Channels**, **Automations**, **Archive**, and **Preview**.

Use the report builder on **Campaigns** to choose blocks such as recently added media, watch stats, and repair status. Preview the message before a real send. Each campaign has a **Frequency** of **Manual only**, **Weekly**, or **Monthly**. **Send test**, **Send campaign**, and **Campaign History** are on the same tab.

A **Per-user digest** emails each opted-in Jellyfin user their own continue watching, requests, and recently added titles. A house digest goes to the recipient list you configure. Emails use each recipient's language when one is known, and the theme can follow the season.

## Scheduled sends

The **Newsletter Campaigns** task checks every five minutes. On each run it sends any campaign whose schedule is due, then any automatic emails that are due. A campaign is sent once per scheduled slot, and never for a slot from before the campaign was created.

## Post the digest to Discord or Telegram {#channels}

**Open:** Settings → Newsletter → Channels

Channels post the same digest to Discord or Telegram as well as email. They are off until you turn them on.

1. For Discord, turn on **Post this digest to Discord** and paste a **Discord webhook URL**.
2. For Telegram, turn on **Post this digest to Telegram**, then enter the **Telegram bot token** and **Telegram chat ID**. The bot must be allowed to post in that chat.
3. Select **Save channels**. The **Discord embed preview** and **Telegram preview** show what will be posted.

A channel post goes out after every successful campaign send, whether scheduled or manual. Channels have their own settings. Discord webhooks set up in **Settings → Webhooks** are not used here. Saved webhook URLs and bot tokens are stored encrypted.

## Automatic emails {#automatic-emails}

**Open:** Settings → Newsletter → Automations

Automatic emails are sent by the same five-minute task, but they don't follow a campaign schedule. Each one fires on its own trigger. Each one is off until you turn on **Enable this email**, then select **Save automations**. The preview panel shows a sample of the selected email.

| Email | Trigger | Who gets it |
| --- | --- | --- |
| **Wizarr welcome email** | Someone is new to the server: their first play, or their latest sign-in if they have no plays yet, is within the last 14 days. Sent once per person. It never creates a Wizarr invite. | That user |
| **Milestone emails** | A user reaches 100, 500, or 1,000 plays, or one year since their first play. Each milestone is sent once. Milestones that were already passed when you turned the email on are not sent. | That user |
| **Weekly admin digest** | Once a week: storage, new items, and activity for the last 7 days. | Admins and owners with an email address |
| **Welcome-back email** | No play for **Days inactive** (default 30, from 7 to 365). Includes a few new titles. Repeats at most once a week while the person stays inactive. | That user |

An automatic email is only sent to people with an email address. Nothing is sent while notifications are disabled on the server (`JG_DISABLE_NOTIFICATIONS=1`). The same switch also stops channel posts.

## Public archive {#archive}

**Open:** Settings → Newsletter → Archive

Every successful send is added to the newsletter archive. Turn on **Enable the public archive page** and select **Save archive settings** to publish it. Anyone with the link can then read published digests. **Archive preview** shows the page before you turn it on, and **Open public archive** opens the live page.

## If mail does not arrive

| Symptom | Next check |
| --- | --- |
| Authentication failed | Username, password, and whether the provider wants an app password. |
| Connection timed out | Host and port reachable from the JellyGlance container, not only from your browser. |
| Certificate error | TLS mode matches the port. Implicit TLS is the `465` style. |
| Test succeeds, scheduled mail does not | The campaign is enabled, recipients are set, and the schedule has passed. Check send history on the Newsletter page. |

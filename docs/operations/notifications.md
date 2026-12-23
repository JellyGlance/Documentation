# ![Discord](../icons/selfhst/discord.svg){ .page-brand } Notifications and webhooks

Send JellyGlance events to Discord, Gotify, ntfy, Telegram, or another supported destination. Configure these under **Settings → Webhooks**.

## Create a destination

1. Add a webhook and give it a descriptive name, such as `Discord — server health`.
2. Select the destination type and enter its URL.
3. Enable the events you need. Start with a small selection so important alerts are easy to notice.
4. Add required headers, save, and use the webhook's **Test** action.
5. Confirm delivery in both JellyGlance's delivery history and the destination app.

![Webhook configuration and event options](../screenshots/settings-webhooks.png)

*Select a destination, configure its URL, and choose the events it should receive. Names and example values vary by installation.*

## Destination setup

=== "Discord"

    Create or obtain a Discord incoming webhook for the intended channel. Select **Discord** in JellyGlance and paste its complete URL:

    ```text
    https://discord.com/api/webhooks/WEBHOOK_ID/WEBHOOK_TOKEN
    ```

    The URL itself grants permission to post. Do not paste it into public logs or issues. Send a test and confirm it reaches the correct channel.

=== "Gotify"

    Create an application in Gotify and copy its application token. Select **Gotify** and use the message endpoint:

    ```text
    https://gotify.example.com/message?token=APP_TOKEN
    ```

    Use an application token, not a client token. If using public image cards, the destination must be able to reach the configured `JS_PUBLIC_URL`; see [configuration](../reference/configuration.md#reverse-proxy-and-public-urls).

=== "ntfy"

    Select **ntfy** and enter the topic URL you subscribe to:

    ```text
    https://ntfy.example.com/jellyglance
    ```

    For a protected server/topic, add an `Authorization` header with value `Bearer YOUR_ACCESS_TOKEN` using the webhook's Headers setting. Confirm the token can publish to that topic. Subscribe in ntfy before testing. See the upstream [publishing documentation](https://docs.ntfy.sh/publish/) for topic authentication.

=== "Telegram"

    Obtain a bot token and the destination chat ID. Make sure the bot can message that chat. Select **Telegram** and use:

    ```text
    https://api.telegram.org/botBOT_TOKEN/sendMessage?chat_id=CHAT_ID
    ```

    Replace both placeholders. For a group, verify the bot belongs to the intended group and has permission to send messages. The bot token is secret even though it appears in the URL.

=== "Pushover"

    Select **Pushover** and supply the application token and destination user key:

    ```text
    https://api.pushover.net/1/messages.json?token=APP_TOKEN&user=USER_KEY
    ```

    Keep the full URL private and verify delivery with the test action.

## Choose useful events

| Need | Events to consider |
| --- | --- |
| Know when something fails | **Task failed**, **Integration health warning**, **Threshold alert** |
| Track new media | **New media synced**, **Airing today digest**, **Calendar refreshed** |
| Follow downloads | **Download added**, **Download completed**, **Download failed**, **Downloads refreshed** |
| Confirm maintenance and backups | **Task started**, **Task completed**, **Task failed** |
| Watch playback | **Playback started**, **Playback ended**, **Overnight playback digest** |
| Monitor access | **New Jellyfin client**, and **Invite created**, **Invite deleted**, **Invites refreshed** when Wizarr is configured |
| Summaries | **Ops digest** when failed jobs, stuck downloads, or webhook failures pile up, and **Leaving soon** when a cleanup rule queues titles |

**Threshold alert** covers stuck downloads, low disk space, failed server jobs, and new devices. Review quiet hours and card appearance settings as well. Keep separate destinations if operational alerts and new-media notices belong in different channels.

## Built-in alerts {#built-in-alerts}

Some alerts reuse the events above, so a webhook that already has the event picks them up without extra setup.

### App outages

JellyGlance checks Jellyfin and every configured app every five minutes. When one fails two checks in a row after being up, it sends one alert. It sends another when the app is back. Several apps going down in the same check produce one message that lists them all.

- **Webhooks:** delivered as the **Integration health warning** event.
- **In JellyGlance:** shown under the **App outages** category in **Settings → Notifications**.

The same **Integration health warning** event is also sent by the hourly **Integration Health Check** task when apps still need setup or testing. Per-app uptime and outage history are on the [Integrations page](../integrations.md#integration-health).

### Backup results

**Open:** Settings → Backup → Notifications

Backups can tell you when they succeed or fail. Turn on **Tell me when a backup succeeds** or **Tell me when a backup fails**, then select **Save schedule**. Failure alerts are on by default. The settings cover scheduled and manual backups, and each message names the schedule that ran.

Backup alerts are sent as **Task completed** and **Task failed** events, so at least one webhook must have the matching event enabled. Each toggle has a **Send test** button that sends a sample message and shows the result. `Not sent: no webhook listens for this event.` means no enabled webhook has that event. See [backup and restore](backup-restore.md#scheduling-and-retention) for schedules.

## In-app notifications {#in-app}

**Open:** Settings → Notifications

These notifications appear inside JellyGlance and, if you allow them, as desktop or mobile notifications from the browser. They do not use webhooks.

- **Delivery:** **In-app pop-ups (toasts inside JellyGlance)**, **Desktop notifications**, and **Mobile notifications**. Desktop and mobile notifications need browser permission and HTTPS. By default they are only sent when JellyGlance isn't in focus.
- **What to notify about:** **Library syncs**, **Playback history sync**, **Backups**, **Tasks and maintenance**, **Downloads**, **Task errors**, **App outages**, and **Playback started**. All are on by default except **Playback started**.
- **How much to show** and **In-app pop-ups:** choose how many notifications to show, and the pop-up screen position and display duration.

## Outbound webhook rules {#webhook-rules}

**Open:** Settings → Notifications → outbound webhook rules

Rules send a JSON `POST` to Home Assistant, ntfy, Discord or any URL when a trigger fires.

1. Pick a trigger, for example a stuck or failed download, Cleanuparr needing attention, low disk space, or playback starting.
2. Optionally filter on any field of the event.
3. Add headers if the receiver needs them.
4. Use the default body or write your own JSON with placeholders. **Preview** shows the payload.
5. Send a test, then save.

Recent deliveries show the status code or error. Saved URLs and header values are encrypted and hidden after saving.

## Diagnose delivery failures

- **Test fails immediately:** verify URL, credentials, destination type, and network access from the app container.
- **Test succeeds but an event does not arrive:** confirm that event is enabled, the webhook is enabled, and quiet hours do not explain the result.
- **Provider returns `401` / `403`:** check token type, permissions, and revocation.
- **Provider returns `429`:** reduce event volume and inspect provider rate-limit guidance.
- **Image missing but text arrives:** inspect the image URL and whether the receiving service can fetch it.

The **Webhook Health Check** task sends a test task-completed event through enabled task webhooks; it is not a universal test of every event selection. See [task reference](../reference/tasks.md).

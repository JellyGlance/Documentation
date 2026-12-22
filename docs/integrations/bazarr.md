# ![Bazarr](../icons/selfhst/bazarr.svg){ .page-brand } Connect Bazarr

Show subtitle automation health next to the rest of the media stack. Bazarr does not fill the JellyGlance release calendar.

## Before you begin

- Finish Bazarr's own setup and confirm it can see Sonarr or Radarr.
- Sign in to JellyGlance with permission to manage integrations.
- Have the API key under Bazarr **Settings → General**.

## Choose the connection URL

=== "Shared Docker network"

    ```text
    http://bazarr:6767
    ```

    `6767` is Bazarr's default port. Both containers must share a Docker network.

=== "LAN or NAS"

    ```text
    http://192.168.1.50:6767
    ```

    Use the address the JellyGlance container can reach. `localhost` inside JellyGlance is JellyGlance itself.

=== "Reverse proxy"

    ```text
    https://bazarr.example.com
    ```

    Include a path prefix if Bazarr is served under one. A proxy login page can block the API.

## Configure JellyGlance

1. Open **Settings → Integrations → Arr Apps**. Enable **Bazarr**.
2. Enter the base URL and API key.
3. Run the connection test. A successful test reports the Bazarr version.
4. Save the integration.
5. Open **Automation Health** and confirm Bazarr is listed with the other automation services.

Subtitle languages, providers, and Sonarr or Radarr links stay in Bazarr. JellyGlance reads status; it does not edit those settings.

## Pair Bazarr with Sonarr and Radarr instances {#pairing}

If you run more than one Bazarr, for example one per Sonarr and Radarr pair, add each with **Add instance** on **Settings → Integrations → Arr Apps** and tell JellyGlance which instances it serves.

1. Open the Bazarr card. **Serves** lists your connected Sonarr and Radarr instances.
2. Tick the instances this Bazarr is set up for. Leave all unticked if it serves everything.
3. Save the integration.

Every connected Bazarr is used. Subtitle searches from [Subtitle and audio gaps](../guide/server-tools.md#subtitle-gaps) try paired Bazarrs first, and skip a Bazarr paired only with the other kind, such as a Sonarr-only Bazarr for a movie. On **Automation Health**, the **Arr instances** panel shows each Bazarr with its version, its own health warnings, and the instances it is paired with. Bazarr issues read as `<path>: <issue>`.

## Common connection problems

| Symptom | Next check |
| --- | --- |
| Connection refused | Correct host and port; Bazarr running; container networking. |
| `401` or `403` | API key from Bazarr General settings, with no extra spaces. |
| `404` | Base URL only. Remove `/settings` or other UI paths. |
| Test succeeds but Automation Health is empty | Integration is saved and enabled, then open **Automation Health** again. |

See [Prowlarr](prowlarr.md) for indexer health on the same page, and [troubleshooting](../guide/troubleshooting.md) for log collection.

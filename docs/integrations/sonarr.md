# ![Sonarr](../icons/selfhst/sonarr.svg){ .page-brand } Connect Sonarr

Bring upcoming episode dates, monitored series context, and integration health into JellyGlance.

## Before you begin

- Finish the service's own setup and confirm it works directly.
- Sign in to JellyGlance with permission to manage integrations.
- Have the API key under Sonarr Settings → General → Security. Reveal advanced settings if that section is hidden.

## Choose the connection URL

=== "Shared Docker network"

    Use the service name and its internal port:

    ```text
    http://sonarr:8989
    ```

    Both containers must be on the same Docker network. Replace the service name if yours differs.

=== "LAN or NAS"

    Use the server's LAN IP and the published service port:

    ```text
    http://192.168.1.50:8989
    ```

    Replace the example IP and port with your deployment's values. The JellyGlance container must be able to reach them.

=== "Reverse proxy"

    Use the service's configured HTTPS base URL, including any path prefix:

    ```text
    https://sonarr.example.com
    ```

    A proxy login page can block API calls. Prefer a reachable internal address or a deliberate API access policy; do not disable authentication globally.

Do not paste a browser page such as `/web/`, `/settings`, or a URL fragment. Do not append an API endpoint to the base URL.

## Configure JellyGlance

1. Open **Settings → Integrations → Arr Apps**. Select and enable the matching service.
2. Enter the base URL and API key.
3. Run the connection test and resolve any error before continuing.
4. Save the integration.
5. Run **Arr Calendar Sync** under **Settings → Tasks** if you need a fresh check or sync.

## Verify it works

Open **Calendar** and compare an upcoming episode with Sonarr. A successful connection can still produce an empty calendar if there are no applicable releases. Confirm the title is configured in Sonarr before troubleshooting JellyGlance.

JellyGlance reads service data; configure quality profiles, root folders, indexers, and download clients in Sonarr itself. [Servarr documents API keys under General → Security](https://github.com/Servarr/Wiki/blob/master/sonarr/settings.md).

## More than one instance {#multiple-instances}

Run a second Sonarr, for example one for 4K or anime, as its own instance. Existing single-instance setups keep working: the first connected Sonarr stays the default.

1. On **Settings → Integrations → Arr Apps**, select **Add instance** and choose **Sonarr** as the **App type**.
2. Give the new card a **Name**, such as `Sonarr 4K`. The name is shown on the card and around JellyGlance.
3. Optionally enter **Tags**, comma separated, such as `4k` or `anime`.
4. Enter its URL and API key, run the connection test, and save.

With two or more instances connected:

- **Calendar** shows an instance filter once two of the same Arr app are connected or any tags are set. Choose **All instances**, one instance by name, or a tag such as **Tagged 4k**. The choice is kept with your saved calendar defaults.
- **Requests → Rules → Smart routing**: a routing rule's **Send to** picks which Sonarr and root folder gets matching TV requests, and **4K request** files it as a 4K request. **Seerr default** leaves the choice to Seerr. The list comes from the Sonarr servers set up in Jellyseerr or Overseerr, so add each instance there too. A server or folder picked by hand on the request form still wins, and so does a person's own folder. The routing log records where each request was sent.
- **Automation Health** has an **Arr instances** panel: one card per instance with its version, tags, health warnings, and free space per root folder. **Check again** refreshes it. An instance whose saved key is missing or can no longer be read is listed with that problem rather than hidden.
- **Compare Sonarr instances** appears in the same panel. Select **Compare** to see titles in more than one instance, titles in only one, and titles monitored in one but not another. Titles are matched by TVDB ID; each list shows the first 200 titles.

## Common connection problems

| Symptom | Next check |
| --- | --- |
| Connection refused | Correct host and port; service running; container networking. |
| Name cannot be resolved | Service name exists on a shared network; use a reachable LAN address otherwise. |
| `401` or `403` | Correct service API key, no surrounding spaces, and no proxy authentication interception. |
| `404` | Base URL and any configured URL prefix; remove extra UI/API paths. |
| Certificate failure | Correct HTTPS hostname and a certificate trusted by the backend. |
| Test succeeds but data is missing | Saved/enabled integration, completed sync, source data, and your assigned role. |

See [troubleshooting](../guide/troubleshooting.md) for log collection and [task reference](../reference/tasks.md) for refresh behaviour.

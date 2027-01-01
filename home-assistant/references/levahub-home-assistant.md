# Levahub Home Assistant operations

## Runtime layout

- Namespace and resources: `k8s/services/home-assistant/home-assistant.yaml`.
- Deployment: `k8s-worker-02-msi`, `hostNetwork: true`, `dnsPolicy: ClusterFirstWithHostNet`, `Recreate` strategy, chart `pajikos/home-assistant 0.3.*`.
- Container: privileged with `NET_ADMIN` and `NET_RAW`; `TZ=UTC` in the manifest, while Home Assistant's configured timezone is `Europe/Copenhagen`.
- Storage: `home-assistant-config-local` PVC, 10 GiB, storage class `local-path`; the volume is mounted at `/config`.
- Devices: host USB Zigbee dongle mounted from `/dev/serial/by-id/...` to `/dev/ttyZigbee`; host `/run/dbus` mounted for BlueZ/Bluetooth.
- UI route: tailnet Gateway HTTPRoute `hass.levahub.net` to Service port 8123; it is not on the public Gateway.
- MCP route: OpenCode reaches Home Assistant through the in-cluster Service using `http://home-assistant.home-assistant.svc.cluster.local:8123/api/mcp` and a per-instance long-lived token. Cilium allows OpenCode egress to `remote-node` port 8123.

## Configuration internals

- The Helm chart renders ConfigMap `hass-configuration` and init script `init-script`. On every pod start the init container runs `init.sh` in `/mnt/init/init.sh`.
- `forceInit: true` backs up `/config/configuration.yaml` to `configuration.yaml.YYYYMMDD_HHMMSS`, keeps the 10 newest copies, then deep-merges the template into the existing configuration with `yq`.
- `configuration.yaml` includes `automations.yaml`, `scripts.yaml` and `scenes.yaml`. Themes, `www`, `custom_components`, `.storage`, `zigbee.db`, recorder database and `backups` all live on the PVC.
- On a fresh install the init script seeds `.storage/http` from `http-storage.json` with reverse-proxy settings and trusted proxies. HTTP settings are managed in the UI since HA 2026.8; do not add an `http:` block to `configuration.yaml`.
- The chart defaults are not a complete inventory of live integrations; inspect with the MCP `config__get_config_entries`. Configuration entries and their options/secrets are managed in Home Assistant's `.storage`, not in Git.
- Backups: local automatic backups are created by Home Assistant. Backrest's `home-assistant-backup-copy.yaml` CronJob runs at 05:00 UTC on MSI, copies completed `*.tar` archives from the config PVC `backups` into `/srv/nfs/config/home-assistant-backups`, and the Backrest `home-assistant` plan snapshots them at 05:15 UTC to QNAP Restic repository `home-assistant`. See `k8s/services/backrest/README.md`.

## Known dependency patterns

The live instance is used for household lighting and Zigbee/ZHA controls, Hue lights and scenes, room climate monitoring, energy/water/heating dashboards, Skoda/EV charging and smart charging, the Adano mower, and notifications/monitoring integrations. Dependencies to check before changing the deployment:

- MSI host networking and DNS; the container shares the MSI network namespace.
- The exact Zigbee USB dongle path in `home-assistant.yaml` and host `/run/dbus`; changing nodes or USB hardware breaks ZHA/Bluetooth.
- PVC availability: it is local to `k8s-worker-02-msi` and uses `local-path`; do not schedule Home Assistant on another node without migrating state.
- Outbound HTTPS to cloud integrations (Škoda Connect, Eloverblik, Energi Data Service, Zaptec, Monta and others) and local network access to Hue bridges/devices.
- Backrest/NFS/QNAP path for backup archives.
- Tailnet Gateway and DNS for `hass.levahub.net`.

## Editing dashboards through the WebSocket API

The Home Assistant MCP has no dashboard read/write tool. In this environment the verified route is to run a small Bun script in the OpenCode pod using:

```sh
BUN_BE_BUN=1 /usr/local/bin/opencode script.mjs
```

Read `process.env.HOME_ASSISTANT_TOKEN` inside the script and never print it. Connect to `ws://home-assistant.home-assistant.svc.cluster.local:8123/api/websocket`, send `{type:"auth", access_token:...}` after `auth_required`, then use:

- `lovelace/config` with `url_path` (for example `dashboard-home`) to read the current config.
- `lovelace/config/save` with `url_path` and the complete modified `config` to save.
- `lovelace/dashboards/list` to enumerate dashboards.

Modify the returned JSON in code rather than rebuilding it by hand, verify referenced entities against live states, and save only after the user asks for a dashboard change. The same WebSocket connection supports backup/statistics/other admin commands, but use only what is needed.

## Editing YAML config on the PVC when the MCP cannot

The Kubernetes MCP is read-only with no pod exec. For files not managed by the GitOps ConfigMap, a verified config-only restore workflow is:

1. Create a fresh unprotected, config-only backup through WebSocket `backup/generate` with `include_database:false`, `include_homeassistant:true`, `include_all_addons:false` and `include_folders:[]`; wait for `backup/info` to show it completed.
2. Download it from `/api/backup/download/{backup_id}?agent_id=backup.local` with the token, extract `homeassistant.tar.gz`, modify the file(s), repack preserving the `data/` root, update `backup.json` slug/name/date, and upload it with `POST /api/backup/upload?agent_id=backup.local` as multipart form data.
3. Send `backup/restore` with the new `backup_id`, `agent_id:"backup.local"`, `restore_homeassistant:true`, `restore_database:false` and no password for the unprotected backup. Home Assistant restarts; the database and `backups` folder are kept, while all other config files are replaced by the snapshot. Make the backup immediately before editing so recent changes are included.
4. Wait for the API to return, then verify `homeassistant.check_config`, repairs and logs. Delete temporary backups with `backup/delete`.

Do not use this workflow for ordinary integration/entity changes that the MCP supports directly. Never run it without a fresh backup and never print backup passwords from `backup/config/info`.

## Updating Home Assistant itself

1. Inspect `k8s/services/home-assistant/README.md` and `home-assistant.yaml` plus the current chart values before editing.
2. Change the HelmRelease chart version/range or explicit image values only as supported by the pajikos chart; keep hostNetwork, dongle, D-Bus, PVC and security context intact.
3. Open a levahub PR with the documentation update required by `levahub-documentation`. Do not apply directly to the cluster.
4. After Flux reconciles, wait for the new Deployment, then check `system_health__get_system_info`, repairs, logs and each critical integration. If a change breaks access, revert through a new PR.

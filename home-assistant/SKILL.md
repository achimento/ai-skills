---
name: Home Assistant
description: Use when working on the Levahub Home Assistant instance or its custom integrations, including dashboards, entities, automations, config entries, repairs, backups, updating Home Assistant itself, and developing or updating achimento/homeassistant-watts-on.
---

# Home Assistant

Home Assistant is live household automation and monitoring, not a throwaway service. Read the current state first and only perform actions the user asks for. Load `devops-engineer` for operational or manifest work, `levahub-documentation` before touching achimento/levahub, `technical-writer` for documentation, and `unslop` before changing dashboards or UI.

## Access and safety

- Use the `home-assistant` MCP for live state, entity discovery, config entries, repairs, entity settings, automations, scripts, system logs, statistics and service calls. Prefer reads before writes.
- The Kubernetes MCP is read-only: no exec, apply, delete or Secret reads. Cluster changes go through a levahub pull request and Flux; host bootstrap changes go through Ansible and a pull request.
- Never print or commit `HOME_ASSISTANT_TOKEN`, provider tokens, API keys, passwords or config-entry secrets. Some MCP/config responses contain secrets; keep them out of chat and files.
- Home Assistant has no shell access through this environment. Do not try to bypass that. For Lovelace edits and YAML-file work, follow the verified procedures in [references/levahub-home-assistant.md](references/levahub-home-assistant.md).
- Back up before risky changes and delete temporary backups afterwards. Do not reload integrations blindly; verify whether unload clears long-term statistics first.

## Maintain and update Home Assistant

- Source of truth for the deployment is `k8s/services/home-assistant/home-assistant.yaml` in `achimento/levahub`, with its namespace documentation in `k8s/services/home-assistant/README.md`.
- Home Assistant runs as a Container Deployment on `k8s-worker-02-msi` with host network, a 10 GiB local-path config PVC, the Sonoff Zigbee USB dongle at `/dev/ttyZigbee`, and host `/run/dbus` for Bluetooth. The chart is `pajikos/home-assistant 0.3.*` and uses `Recreate` rollout strategy.
- Update Home Assistant by changing the Helm chart/version through a levahub PR, letting Flux reconcile, and verifying with `system_health__get_system_info`, repairs, relevant integration states and logs after the restart. Do not patch the running pod.
- The chart init container merges its `hass-configuration` ConfigMap template into `/config/configuration.yaml` on every start (`forceInit: true`) and keeps the 10 newest `configuration.yaml.*` backups. Persistent configuration, `.storage`, `custom_components`, dashboards, databases and backups live on the PVC, not in Git.
- Backups: Home Assistant creates local automatic backups; the `home-assistant-backup-copy` CronJob stages them at 05:00 UTC into the MSI config export; the Backrest `home-assistant` plan snapshots them at 05:15 UTC to the QNAP Restic repository. Recovery means restoring Home Assistant data plus the matching archive, not restoring only the manifest.
- After changes, check `homeassistant.check_config`, the repairs list and system log; confirm the UI/API is reachable through the tailnet route `hass.levahub.net`.

## Dashboards and UI

- Discover entities and current states with the Home Assistant MCP. Verify every entity ID exists before saving dashboard changes.
- The MCP has no Lovelace editor tool. Edit dashboards through Home Assistant WebSocket API at `ws://home-assistant.home-assistant.svc.cluster.local:8123/api/websocket` using the `HOME_ASSISTANT_TOKEN` environment variable without printing it: fetch `lovelace/config` for the `url_path`, modify the JSON, save with `lovelace/config/save`.
- Keep the Home dashboard consistent: room popups place climate/temperature sections above lights, lights stay directly controllable, insight rows use three aligned rounded cards, and popup spacing is 8px. Avoid changing component sizes unless asked; use muted semantic colors and verify layouts before finishing.
- Prefer existing patterns (Bubble Card separators/popups, custom:button-card, custom:mini-graph-card, apexcharts-card, hue-like-light-card) before adding new card types. Check `dashboard-home` conventions first.

## Develop and update the Watts On integration

- Repo: `achimento/homeassistant-watts-on`. Home Assistant consumes it as a custom component in `/config/custom_components/watts-on` through Marketplace/HACS; Kubernetes does not install it. Details and update steps are in [references/watts-on-integration.md](references/watts-on-integration.md).
- Every change goes through a branch and pull request. Read the existing code and README first; keep the integration domain `watts-on` and existing unique IDs/entity contracts unless migration is planned.
- Use provider credentials only through the config flow or existing config entry. Never log, print or commit passwords or tokens. Token refreshes update the config entry data.
- Test changes by installing/updating through Home Assistant's Marketplace/HACS entry (or the documented manual flow), restarting/reloading safely, then checking entities, attributes, coordinator errors and logs with the MCP.
- Known cautions: the API is reverse-engineered and login flow may change; cumulative totals are the `statistics` sensors (`total_increasing`), while hourly/day/week/month/year sensors are per-period snapshots with bounded `data` attributes and no `state_class`—do not set `total_increasing` on them or expose full-history attributes. The repo has pytest/ruff CI; run its checklist before opening a PR.

## References

- [Levahub Home Assistant operations](references/levahub-home-assistant.md): deployment, network, MCP, dashboard/config workflows and recovery.
- [Watts On integration](references/watts-on-integration.md): code layout, API/coordinator/sensor contracts, install/update and development checks.

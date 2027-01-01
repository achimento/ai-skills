# Watts On integration (achimento/homeassistant-watts-on)

## Repository layout

- `custom_components/watts-on/manifest.json`: domain `watts-on`, `integration_type: service`, config flow enabled, `iot_class: cloud_polling`, no Python requirements, version `0.2.0` (minimum Home Assistant `2026.12` in `hacs.json`).
- `custom_components/watts-on/__init__.py`: builds `WattsOnApi` from config-entry `username`, `password` and stored `tokens`; performs `async_config_entry_first_refresh()`; stores `WattsOnRuntimeData(coordinator, api)` in `entry.runtime_data`; forwards `sensor`. Config entry version 2 migration adds a hashed account unique ID.
- `config_flow.py`: validates username/password with `WattsOnApi.validate_credentials()` (login plus device discovery); handles duplicate accounts, reauthentication and reconfiguration. Credentials remain stored in config-entry data.
- `coordinator.py`: `DataUpdateCoordinator` polling every 30 minutes; calls `api.fetch_data(tz, limits=HISTORY_LIMITS)` in the executor; maps auth failures to `ConfigEntryAuthFailed`, connection/API failures to `UpdateFailed`, creates repair issues for login-flow/data-format/no-device failures and persists refreshed tokens to the config entry.
- `const.py`: sensor descriptions for water and heating; units `m³`/`MWh`, display precision 3, history limits (hourly 96, daily 35, weekly 13, monthly 24, yearly 5). Cumulative `statistics` sensors are `total_increasing`; hourly/day/week/month/year sensors have no state class.
- `sensor.py`: `WattsOnSensor` per description, grouped under a **Watts On** `DeviceInfo` service device with `has_entity_name` and translation keys. Existing unique IDs are preserved (`watts on-water-statistics`, `watts on-water-statistics_day`, etc.).
- `diagnostics.py`: redacts username, password, tokens and device IDs; reports totals, last readings, series lengths and coordinator state.
- `pywatts_on/watts_on.py`: HTTP client for Watts On's reverse-engineered Azure AD B2C PKCE login, refresh-token fallback, session GET retries, device discovery, auth retry and single-pass timezone-aware aggregation. Exceptions live in `pywatts_on/exceptions.py`.
- `tests/`: pytest + `pytest-homeassistant-custom-component` tests for pure helpers, HTTP flows, config/reauth/reconfigure flows, migration, sensors, diagnostics and coordinator mapping.
- `pyproject.toml`, `requirements_test.txt`, `.github/workflows/ci.yml`: ruff + pytest CI.

## Entities and data contract

For each utility (`water`, `heating`) the integration creates:

- `statistics` (`sensor.watts_on_water_statistics`, `sensor.watts_on_heating_statistics_2` on the current live install): cumulative total across all valid readings, `state_class: total_increasing`, attribute `last_reading`.
- `statistics_hourly`: latest hourly bucket and last 96 hourly entries as `{"hour": ISO8601, "value": number}`.
- `statistics_day` / `statistics_week` / `statistics_month` / `statistics_year`: latest bucket and bounded history (35/13/24/5 entries) as `{"date": "YYYY-MM-DD", "value": number}`, with `month`/`year` added on monthly/yearly entries.

Buckets use Home Assistant's configured timezone. `parse_readings()` sorts input, keeps zero values, skips negative/future/invalid readings and handles both `vol` (water) and `En` (heating). All `data` attributes are intentionally small (well below Home Assistant's 16 KB recorder limit). Do not reintroduce full-history attributes.

Existing live entity IDs keep historical suffixes/generated IDs because unique IDs are unchanged; new hourly sensors are new entities. Do not confuse them with legacy command-line sensors named `sensor.watts_water_*` / `sensor.watts_heating_*` backed by `/config/scripts/watts.py`; those should be removed once dashboards use the integration sensors.

## Using and updating inside Home Assistant

- Installation: add `https://github.com/achimento/homeassistant-watts-on` as a custom repository in Home Assistant Marketplace (or HACS/manual copy), install, then add **Watts On** under Settings > Devices & services with a Watts On app account whose utility meter is linked.
- The live HA instance has it installed through Marketplace. Marketplace versions come from GitHub releases; without a release it falls back to the latest default-branch commit and shows a SHA.
- Update/release workflow:
  1. Bump `manifest.json` `version`.
  2. Merge the pull request to `main`.
  3. Publish a GitHub release/tag with the same version.
  4. Refresh Marketplace and install the update from Home Assistant, then restart Home Assistant so Python custom-component modules reload.
  5. Verify the config entry is `loaded`, sensors update, attributes stay bounded, no repair issues exist and logs are clean.
- Credentials/token refreshes live in the config entry under `.storage`; never edit `.storage` by hand. Reauthentication and Reconfigure are the supported credential update paths.
- Verify after install/update with the MCP: config entry state, sensor states/attributes, `update.watts_on_update`, repairs and `custom_components.watts-on` system log entries.

## Development workflow

1. Read the repository first; keep `domain: watts-on`, existing unique IDs and entity IDs stable so config entries and dashboards continue working.
2. Keep network/auth/aggregation logic in `pywatts_on`, HA lifecycle in `__init__`/`coordinator`, and entities in `sensor.py`/`const.py`.
3. Never log or commit usernames, passwords, tokens or device IDs. Run tests and ruff locally (`pytest -q`, `ruff check .`, `ruff format --check .`); CI runs the same checks.
4. Add tests for behavior changes. Use MockConfigEntry/config-flow tests with patched `WattsOnApi` methods; never require live credentials in tests.
5. Open a pull request with a summary and test evidence, then deploy only after merge/release.

## Known limitations and pitfalls

- The API is reverse-engineered from the Watts On app; Azure AD B2C login or API payloads can change. The integration now surfaces this as repair issues (`login_flow_changed`, `data_format_changed`, `no_devices`) and auth failures trigger reauth.
- The integration currently uses the first water and first heating device returned by Watts On; multiple meters per account are not supported.
- Existing live total entities (`sensor.watts_on_water_statistics`, `sensor.watts_on_heating_statistics_2`) were previously broken at 0.0 while carrying `total_increasing`; when upgrading, consider clearing recorder statistics for them so the new cumulative total does not create a one-time spike in long-term statistics.
- Hourly and period sensors intentionally have no `state_class`; do not set `total_increasing` on rolling/period summaries.
- Polling is fixed at 30 minutes; there is no options flow. The integration exposes trimmed history in attributes rather than full raw history.

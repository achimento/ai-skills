# Watts On integration (achimento/homeassistant-watts-on)

## Repository layout

- `custom_components/watts-on/manifest.json`: domain `watts-on`, config flow enabled, `iot_class: cloud_polling`, no Python requirements, version `0.1.0` at time of verification.
- `hacs.json`: HACS metadata with `country: DK` and `homeassistant: 2025.4` minimum.
- `custom_components/watts-on/__init__.py`: creates `WattsOnApi` from config-entry `username`, `password` and stored `tokens`; creates `WattsOnUpdateCoordinator`; stores updated tokens back into the config entry; forwards the `sensor` platform.
- `config_flow.py`: two-field user form (`username`, `password`), creates entry titled `Watts On`.
- `coordinator.py`: `DataUpdateCoordinator` polling every 1800 seconds; calls `api.fetch_data()` in the executor; persists refreshed tokens and raises `UpdateFailed` on errors.
- `const.py`: sensor descriptions for water and heating; units `m³` and `MWh`, device classes water/energy, state class `total_increasing`, display precision 3.
- `sensor.py`: one `WattsOnSensor` per description; native value is the last value of the matching time series; `extra_state_attributes` exposes the full `data` list.
- `pywatts_on/watts_on.py`: HTTP client for Watts On's Azure AD B2C PKCE login flow, token refresh/fallback login, meter/device discovery and data fetching.

## Entities produced

The current descriptions create water and heating sensors for `statistics`, `statistics_day`, `statistics_week`, `statistics_month` and `statistics_year`. Existing live entity IDs use the prefix `sensor.watts_on_` (for example `sensor.watts_on_water_statistics_day_2` and `sensor.watts_on_heating_statistics_month_2`). Do not confuse them with separate legacy command-line sensors named `sensor.watts_water_*` / `sensor.watts_heating_*` backed by `/config/scripts/watts.py`.

## Using and updating inside Home Assistant

- Installation: add `https://github.com/achimento/homeassistant-watts-on` as a custom integration repository in the Marketplace/HACS UI (or copy the component manually), restart Home Assistant, then add the **Watts On** integration under Settings > Devices & services with a Watts On app account. The integration needs a Watts On account linked to the water/heating provider in the app.
- The live HA instance has it installed through the Marketplace integration; Marketplace/HACS update entities are the intended update path. Publish commits/releases to the GitHub repo and use the update flow in Home Assistant; restart Home Assistant after updating Python code so the custom component module reloads.
- Configuration changes (credentials) are in the config entry under `.storage`; token refreshes are persisted by the integration itself. Do not edit `.storage` by hand.
- Verify after install/update with the MCP: check `config_entries` for `watts-on` state `loaded`, check sensor states and `data` attributes, inspect `system_log__get_entries` for `custom_components.watts-on` errors, and confirm the dashboard uses the correct `sensor.watts_on_*` entities.

## Development workflow

1. Read the repository first; confirm the owner/domain and keep `domain: watts-on` stable so existing config entries and entity IDs continue to work.
2. Create a branch and implement changes; keep API/network code in `pywatts_on` and HA integration concerns in coordinator/sensor/config_flow.
3. Do not log usernames/passwords/tokens. Token state belongs only in the config entry data. Login errors should be clear without exposing credentials.
4. Bump `manifest.json` version (and create a release/tag where HACS expects releases) when preparing an update; keep `hacs.json` minimum HA version honest.
5. Open a pull request with a summary and test evidence. There are currently no automated tests in the repo, so include manual verification steps and consider adding tests/migration logic.
6. Install the branch/updated component in Home Assistant and verify entities, coordinator update success, token persistence and logs before considering the change done.

## Known limitations and pitfalls

- The API is reverse-engineered from the Watts On app's HTTPS traffic; Azure AD B2C login can change. The README notes no official API was available.
- Login uses PKCE with a private client flow in `pywatts_on`; token refresh falls back to a full login if refresh fails.
- No automated tests or config-flow validation beyond the required username/password fields currently exist.
- `extra_state_attributes.data` contains the full daily/monthly/yearly series (over a thousand entries) and can exceed Home Assistant's 16 KB recorder state-attribute limit; recorder drops oversized attributes. Dashboards using `data_generator` read the attributes, so avoid blindly shrinking them without updating dashboards.
- The day/week/month/year sensors are rolling summary values but are declared `total_increasing`; native Home Assistant statistics can therefore over-count these series. Treat them as rolling snapshots (for example for dashboard labels) and do not use them as cumulative meters without fixing state classes/statistics handling.
- Sensor values and attributes are updated every 30 minutes; a coordinator failure keeps the last data but availability reflects `last_update_success`.

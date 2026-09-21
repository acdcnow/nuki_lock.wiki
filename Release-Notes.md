# Release Notes

## 0.9.1

First release of the `nuki_lock` fork. Focus: Home Assistant 2026.9 compliance,
a working options flow and a large set of long-standing bug fixes.

### Breaking changes

* **The domain changed from `nuki_ng` to `nuki_lock`.** The integration appears
  as *Nuki Lock* and provides `nuki_lock.*` services. The old config entry must
  be removed and added again once - see
  [Migration from nuki_ng](Migration-from-nuki_ng). Unique IDs and entity names
  were deliberately kept, so entity IDs, dashboards and automations survive.
* Minimum Home Assistant version is now **2025.1** (`hacs.json`).
* **Service schema**: `nuki_ng.*` services are now `nuki_lock.*` and select the
target device with a `device_id` field (device selector) instead of the
deprecated `target.device.integration` filter. A `target` block still works, so
most automations only need the domain renamed - see the
[migration guide](Migration-from-nuki_ng#6-update-service-calls).

### Fixed

* **`via_device` deprecation warning** ("This will stop working in Home
  Assistant 2027.8.0"): devices are registered once during setup and linked with
  `via_device_id`. The invalid identifiers `("id", ...)` and `("web_id", ...)`
  are gone; a runtime capability check keeps Home Assistant versions before
  2026.9 working.
* **No options flow**: the settings could not be changed after setup. The old
  handler assigned the read-only `OptionsFlow.config_entry` property and was
  never registered. There is now a full options flow with five sections.
* Reauth created a **duplicate config entry** instead of updating the existing one.
* `NukiInterface` ignored its `use_hashed` argument, so hashed bridge
  authentication never worked.
* `info_data()` read `data["info"]` although the coordinator stores
  `bridge_info`, so the bridge lookup always returned an empty dict.
* Toggling a Nuki Web authorization (switch) did not update its state until the
  next poll.
* Unknown protocol enum values raised `ValueError` inside entity properties and
  aborted platform setup.
* Webhook payload keys that were not part of the polling result (for example
  `ringactionState`) were dropped, which made the ring action binary sensor
  unreliable.
* Re-registering the bridge callback deleted **all** callbacks registered on the
  bridge, including the ones created by other tools.
* A missing internal Home Assistant URL aborted setup with `NoURLAvailableError`.
* Sensor entities overrode `SensorEntity.state` (which is `@final` in Home
  Assistant) instead of implementing `native_value`.

### Added

* Options flow: connection (address, port, tokens, HA URL), polling interval,
  bridge/web timeouts, retries, five entity groups, bridge callback management
  and a debug logging toggle. Changes reload the integration automatically.
* `nuki_lock.bridge_update_callback` service to re-register the webhook.
* Lock'n'Go binary sensor (`binary_sensor.nuki_*_lock_and_go`).
* Open/unlatch button entity (`button.nuki_*_open`).
* Config entry reauth flow and duplicate prevention through unique IDs.
* Diagnostics download with redacted tokens.
* Retries and request timeouts for all bridge and Web API calls.
* The last known state is kept on transient outages instead of marking every
  entity unavailable.
* Translations for the flows in English, German, Spanish, French and Portuguese.
* GitHub Actions: hassfest, HACS validation and pytest. Unit tests for the pure
  modules run without a Home Assistant installation.
* Local brand assets (`brand/icon.png`, `logo.png` and their `@2x`/dark variants)
  so HACS validation passes. They are a copy of the assets the upstream `nuki_ng`
  integration uses from the Home Assistant brands repository, so the icon does
  not change for existing users.

### Documentation

* Rewritten README with installation, options reference, entity/service tables
  and troubleshooting.
* New wiki: [Installation](Installation), [Configuration](Configuration),
  [Entities and Services](Entities-and-Services), [Troubleshooting](Troubleshooting),
  [Migration from nuki_ng](Migration-from-nuki_ng),
  [ACD](Architecture-Concept-Document), [SDD](Software-Design-Document).

---

## Older releases

Versions up to **0.5.5** were released as `nuki_ng` by the upstream author:

* <https://github.com/kvj/hass_nuki_ng/releases>

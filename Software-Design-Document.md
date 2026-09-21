# Software Design Document (SDD)

**Project:** `nuki_lock` - advanced Nuki integration for Home Assistant
**Version:** 0.9.1
**Related:** [ACD](Architecture-Concept-Document), [Configuration](Configuration),
[Entities and Services](Entities-and-Services)

---

## 1. Scope

This document describes the internal structure of the integration: modules and
their responsibilities, the data model of the coordinator, the configuration
schema, device and entity mapping, the algorithms for polling, push updates and
actions, the flow design, error handling, the test strategy and how to extend
the integration.

It is written for developers who want to modify or review the code.

---

## 2. Module map

```text
custom_components/nuki_lock/
├── __init__.py        setup/unload, base entities, diagnostics, services, debug logging
├── compat.py          Home Assistant capability detection (via_device_id)
├── config_flow.py     config flow, reauth flow, options flow
├── constants.py       domain, platforms, config keys, options defaults, API constants
├── nuki.py            NukiInterface (HTTP) + NukiCoordinator (polling/push/actions)
├── states.py          state enumerations, action groups
├── util.py            pure helpers (no Home Assistant imports)
├── lock.py            lock platform
├── button.py          button platform (bridge reboot/FW update, open/unlatch)
├── sensor.py          sensor platform
├── binary_sensor.py   binary sensor platform
├── switch.py          switch platform (config switches + Web authorizations)
├── select.py          select platform (opener ring suppression)
├── manifest.json      integration manifest
├── services.yaml      service definitions
├── strings.json       English flow strings (source for translations)
├── translations/      en, de, es, fr, pt-BR
└── brand/             icon/logo (+@2x and dark variants), provenance in brand/README.md
```

| Module | Key objects | Responsibility |
|---|---|---|
| `constants.py` | `DOMAIN`, `CONF_*`, `OPTIONS_DEFAULTS`, ranges, device type tuples | Single source of truth for keys and defaults; no HA imports |
| `util.py` | `parse_enum`, `coerce_int`, `web_id_for_item`, `hashed_query`, `merge_device_update` | Pure, unit tested helpers; no HA imports |
| `states.py` | `BaseStates`, `LockStates`, `LockModes`, `DoorSensorStates`, `DoorSecurityStates`, `LOCK_N_GO_ACTIONS` | Enum values of the Nuki protocol plus tolerant parsing |
| `compat.py` | `SUPPORTS_VIA_DEVICE_ID`, `link_kwargs` | Version-independent device linking |
| `nuki.py` | `NukiInterface`, `NukiCoordinator` | All transport, data aggregation, device registration, actions |
| `__init__.py` | `async_setup_entry`, `async_unload_entry`, `NukiEntity`, `NukiBridge`, `NukiOpenerRingSuppressionEntity`, `async_get_config_entry_diagnostics` | Lifecycle, base classes, services, diagnostics |
| `config_flow.py` | `NukiLockConfigFlow`, `NukiLockOptionsFlow`, `async_validate` | User interaction, validation, options |
| Platforms | entity classes | Mapping coordinator data to Home Assistant entities |

### Layer rules

1. Entities never perform HTTP calls - they call `coordinator.action()`,
   `coordinator.update_config()`, `coordinator.update_web_auth()`.
2. HTTP details stay in `NukiInterface`; URL building, hashing and retries are
   its exclusive concern.
3. `constants.py`, `util.py` and `states.py` never import Home Assistant.
4. `compat.py` is the only module that inspects the Home Assistant API surface.

---

## 3. Data model of the coordinator

`NukiCoordinator.data` (also the payload of the diagnostics download):

```python
{
  "devices": {
    "<nukiId>": {
      "nukiId": 123456789,
      "deviceType": 0,                 # 0/3/4/5 lock, 2 opener
      "name": "Front door",
      "firmwareVersion": "3.5.11",
      "webId": 123456789,              # Web API smartlock id (deviceType as high half)
      "web": True,                     # entry came from the Web API
      "lastKnownState": {              # merged from polling and webhook payloads
        "state": 1, "stateName": "locked", "mode": 2,
        "doorsensorState": 2, "doorsensorStateName": "door closed",
        "batteryCritical": False, "batteryChargeState": 78,
        "keypadBatteryCritical": False, "batteryCharging": False,
        "timestamp": "2026-09-21T20:07:11Z", "ringactionState": False
      },
      "config": {...},                 # Web API /smartlock config section
      "advancedConfig": {...},         # autoLock, ...
      "openerAdvancedConfig": {...},   # doorbellSuppression, ...
      "web_auth": {"<authId>": {...}}, # authorizations (switches)
      "last_log": {"name": ..., "action": ..., "trigger": ..., "timestamp": ...},
      "last_unlock_log": {...},
      "bridge_info": {"rssi": -61, ...}   # scan result of the bridge
    }
  },
  "bridge_info": {"ids": {"hardwareId": 1234}, "versions": {...},
                  "serverConnected": True, "callbacks_list": [...]},
  "callback_registered": True
}
```

Additional coordinator state (not part of `data`):

| Attribute | Type | Purpose |
|---|---|---|
| `api` | `NukiInterface` | Transport |
| `options` | `dict` | Merged `{**entry.data, **entry.options}` |
| `bridge_device_id` | `str \| None` | Device registry ID of the bridge |
| `device_ids` | `dict[str, str]` | nukiId -> device registry ID of the lock/opener |
| `web_device_ids` | `dict[str, str]` | nukiId -> device registry ID of the Web API device |
| `device_links` | `dict[str, dict]` | nukiId -> `device_info` kwargs linking the lock to the bridge |
| `web_device_links` | `dict[str, dict]` | nukiId -> `device_info` kwargs linking the Web API device to the lock |
| `bridge_hook` | `str \| None` | Full webhook URL registered on the bridge |
| `callback_registered` | `bool \| None` | Result of the last callback registration attempt |

---

## 4. Configuration schema

### 4.1 Config entry `data`

| Key | Type | Default | Notes |
|---|---|---|---|
| `address` | str | discovered bridge IP | empty for Web API only |
| `bridge_port` | int | 8080 | 1-65535 |
| `token` | str | - | bridge token |
| `web_token` | str | - | Web API token |
| `hass_url` | str | `get_url(hass)` | must be HTTP for callbacks |
| `name` | str | device name | optional entry title |
| `update_seconds` | int | 30 | 10-3600 |
| `use_hashed` | bool | detected | `bridgeType == 1` |

### 4.2 Options

`OPTIONS_DEFAULTS` in `constants.py` defines every option; the options flow
always writes the complete set, so a missing key means "use the default".

| Key | Type | Default | Range | Used by |
|---|---|---|---|---|
| `update_seconds` | int | 30 | 10-3600 | polling interval |
| `bridge_port` | int | 8080 | 1-65535 | URL building |
| `bridge_timeout` | int | 10 | 5-120 | bridge requests |
| `web_timeout` | int | 15 | 5-120 | Web API requests |
| `retries` | int | 2 | 0-5 | retry loop |
| `enable_callback` | bool | true | - | webhook registration |
| `enable_web_auth` | bool | true | - | authorization switches |
| `enable_rssi` | bool | true | - | RSSI sensor |
| `enable_last_log` | bool | true | - | last log sensors, Lock'n'Go sensor |
| `enable_opener_switches` | bool | true | - | opener continuous mode switch |
| `enable_extra_sensors` | bool | true | - | battery/charging/keypad/door entities |
| `debug_logging` | bool | false | - | log level of `custom_components.nuki_lock` |

Effective configuration is always `{**entry.data, **entry.options}`.

---

## 5. Device and entity mapping

### 5.1 Devices

| Device | Identifier | Parent |
|---|---|---|
| Nuki Bridge | `(nuki_lock, "<hardwareId>")` | none (root) |
| Lock / Opener | `(nuki_lock, "<nukiId>")` | bridge |
| Nuki Web API | `(nuki_lock, "<nukiId>_web")` | lock |

All three are created in `NukiCoordinator.async_register_devices()` during
`async_setup_entry`, **before** `async_forward_entry_setups`. This guarantees
that `via_device_id` always points at an already registered device (HA raises
`DeviceInfoError` otherwise) and makes the device tree independent of platform
setup order.

### 5.2 Entities

| Class | Platform | Unique ID | Name | Data source |
|---|---|---|---|---|
| `Lock` | lock | `nuki-<id>-lock` | `Nuki <name> Lock` | `lastKnownState` |
| `OpenButton` | button | `nuki-<id>-button-open` | `Nuki <name> Open` | action |
| `LockState`, `DoorState`, `LockAndGo`, `BatteryLow`, ... | binary_sensor | `nuki-<id>-<suffix>` | `Nuki <name> <suffix>` | `lastKnownState` / `last_log` |
| `LockState`, `Battery`, `RSSI`, `LastLog`, ... | sensor | `nuki-<id>-sensor-<suffix>` | `Nuki <name> <suffix>` | `lastKnownState` / `last_log` |
| `AuthEntry` | switch | `nuki-<id>-switch-<authId>_auth_entry` | `Nuki <name> authorization: <auth>` | `web_auth` |
| `LockAutoLock`, `LockButtonEnabled` | switch | `nuki-<id>-switch-<suffix>` | `Nuki <name> <suffix>` | `config`/`advancedConfig` |
| `OpenerContinuousMode`, ring suppression bits | switch | `nuki-<id>-switch-<suffix>` | `Nuki <name> <suffix>` | `lastKnownState` / `openerAdvancedConfig` |
| `NukiOpenerRingSuppressionSelect` | select | `nuki-<id>-select-ring_suppression` | `Nuki <name> Ring suppression` | `openerAdvancedConfig` |
| `BridgeVersion`, `BridgeWifiVersion` | sensor | `nuki-bridge-<hwid>-<suffix>` | `Nuki Bridge <suffix>` | `bridge_info` |
| `BridgeServerConnection`, `BridgeCallbackSet` | binary_sensor | `nuki-bridge-<hwid>-<suffix>` | `Nuki Bridge <suffix>` | `bridge_info` |
| `NukiBridgeRestartButton`, `NukiBridgeFWUpdateButton` | button | `nuki-bridge-<hwid>-<suffix>` | `Nuki Bridge <suffix>` | action |

Rules:

* `NukiEntity.device_info` returns the entity's own device identifiers plus
  `**coordinator.parent_link(dev_id)` (link to the bridge).
* `AuthEntry.device_info` uses the Web API device identifiers plus
  `**coordinator.web_parent_link(dev_id)` (link to the lock).
* No entity ever links a device to itself - the Web API device is a child, the
  lock is a child of the bridge.
* Entity names and unique IDs are frozen (ADR-002): changing them would break
  dashboards and automations.

---

## 6. Polling algorithm

```mermaid
flowchart TD
    A["update_interval elapsed"] --> B{"bridge configured?"}
    B -- yes --> C["GET /info, GET /list"]
    C --> D{"enable_callback and URL?"}
    D -- yes --> E["callback/list, callback/add when missing"]
    D -- no --> F["skip callback"]
    E --> G{"web token configured?"}
    F --> G
    B -- no --> G
    G -- yes --> H["GET /smartlock"]
    H --> I["per device: /auth, /log"]
    G -- no --> J["use bridge data only"]
    I --> K{"device list available?"}
    J --> K
    K -- no, previous data exists --> L["return previous data<br/>log warning"]
    K -- no, no data at all --> M["raise UpdateFailed"]
    K -- yes --> N["merge lastKnownState<br/>keep previous values for None"]
    N --> O["attach bridge scan info, web config"]
    O --> P["return data, coordinator notifies entities"]
```

Details:

* Each API block is wrapped in its own `try/except HomeAssistantError`, so one
  failing subsystem never discards the data of the other.
* For every device the previous `lastKnownState`, `web_auth`, `last_log` and
  config sections are reused when the current poll returned nothing.
* `None` values in a fresh poll never overwrite known values.
* `web_id_for_item()` converts a bridge device into its Web API id
  (`deviceType` as the high half of the smartlock id; type 0 stays unchanged).

---

## 7. Push update (webhook) algorithm

1. `NukiCoordinator.__init__` builds the webhook URL
   `"{hass_url}{webhook.async_generate_path('nuki_lock_bridge_hook_<entry_id>')}"`
   and registers the handler with `local_only=True` when a bridge is configured
   and `enable_callback` is true.
2. During polling the callback is ensured via `NukiInterface.bridge_ensure_callback`
   (add only if missing, never delete foreign callbacks).
3. `_hook_handler` reads the JSON body and calls `_add_update(nukiId, body)`.
4. `_add_update` merges the payload into `lastKnownState` using
   `util.merge_device_update` - **keys missing from polling are added**
   (fixes the unreliable ring action, upstream issue #82) while bookkeeping keys
   (`nukiId`, `deviceType`, `name`) are ignored.
5. If `ringactionState` is true, an `async_call_later` task resets it to false
   after `RING_ACTION_RESET_SECONDS` (5 s), which also turns the binary sensor
   off again.
6. `unload()` unregisters the webhook and removes the callback from the bridge.

---

## 8. Action dispatch

```mermaid
flowchart LR
    SVC["lock.lock / lock.open / button / execute_action"] --> A{"bridge configured?"}
    A -- yes --> B["GET /lockAction?action=<n>&nukiId=<id>&deviceType=<t>"]
    A -- no --> C{"web token configured?"}
    C -- yes --> D["POST /smartlock/{webId}/action"]
    C -- no --> E["HomeAssistantError"]
    B --> F["async_request_refresh"]
    D --> F
```

| Action | Bridge code | Web API code | Lock | Opener |
|---|---|---|---|---|
| `unlock` | 1 | 1 | unlock | start ring to open |
| `lock` | 2 | 2 | lock | stop ring to open |
| `open` | 3 | 3 | unlatch | buzz |
| `lock_n_go` | 4 | 4 | lock'n'go | - |
| `lock_n_go_open` | 5 | 5 | lock'n'go + unlatch | - |
| `activate_rto` | 1 | 1 | - | ring to open on |
| `deactivate_rto` | 2 | 2 | - | ring to open off |
| `electric_strike_actuation` | 3 | 3 | - | electric strike |
| `activate_continuous_mode` | 4 | 6 | - | continuous mode on |
| `deactivate_continuous_mode` | 5 | 7 | - | continuous mode off |

Note the different numeric codes for continuous mode: the bridge uses 4/5, the
Web API 6/7 - hence two maps (`BRIDGE_ACTIONS`, `WEB_ACTIONS`).

`Lock.async_lock` leaves continuous mode first (opener only) before locking.

### 8.1 Service registration

```mermaid
sequenceDiagram
    participant U as Automation or UI
    participant S as HA service layer
    participant I as nuki_lock service handler
    U->>S: nuki_lock.bridge_reboot with device_id
    S->>S: merge target into data, validate against services.yaml
    S->>I: ServiceCall with device_id in data
    I->>I: async_extract_config_entry_ids, fallback device registry lookup
    I->>I: coordinator.do_reboot per matching entry
```

Every device-scoped service declares a `device_id` field with a device selector
filtered to `integration: nuki_lock` (`services.yaml`). Home Assistant copies a
`target` block into the service data before validation, so both call styles are
accepted:

```yaml
action: nuki_lock.bridge_reboot
target:
  device_id: 8d159025411a270ecb9024794bc54361
```

```yaml
action: nuki_lock.bridge_reboot
data:
  device_id: 8d159025411a270ecb9024794bc54361
```

`_entries_for_service_call()` prefers `async_extract_config_entry_ids()` and
falls back to `_config_entry_for_device()`, which resolves
`DeviceEntry.config_entry_id` (or `config_entries` on older Home Assistant
versions). A service call without any matching device raises
`HomeAssistantError` instead of silently doing nothing.

---

## 9. Compatibility layer

```python
SUPPORTS_VIA_DEVICE_ID = "via_device_id" in inspect.signature(
    dr.DeviceRegistry.async_get_or_create
).parameters

def link_kwargs(device_id, identifiers=None) -> dict:
    if SUPPORTS_VIA_DEVICE_ID:
        return {"via_device_id": device_id} if device_id else {}
    if identifiers:
        return {"via_device": next(iter(identifiers))}
    return {}
```

* Preferred path: `via_device_id` (device registry ID).
* Fallback: the identifier tuple of an existing device - the parent devices are
  created eagerly, therefore the identifier is guaranteed to resolve.
* Because both `via_device` and `via_device_id` may never be passed together,
  the keyword is chosen centrally and no other module builds device links.

---

## 10. Flow design

```mermaid
stateDiagram-v2
    [*] --> user
    user --> done : valid tokens, unique_id set
    user --> user : validation error
    reauth --> reauth_confirm : credentials rejected
    reauth_confirm --> done : new tokens valid
    reauth_confirm --> reauth_confirm : validation error
    done --> [*]
```

### 10.1 Config flow (`NukiLockConfigFlow`, `VERSION = 1`)

| Step | Behaviour |
|---|---|
| `user` | Prefills discovered bridge address and internal URL; validates on submit with `async_validate`; sets a unique ID (`bridge-<hardwareId>` or `web-<sorted smartlock ids>`) and aborts when already configured |
| `reauth` | Entry point for reauth, delegates to `reauth_confirm` |
| `reauth_confirm` | Asks for new tokens, validates them and calls `async_update_reload_and_abort` - never creates a second entry |

Validation (`async_validate`) returns `(title, error, use_hashed, unique_id)` and
checks, in order: at least one token, token without address, HTTPS callback,
bridge reachability (`/info`, `/list`), Web API reachability (`/smartlock`).

### 10.2 Options flow (`NukiLockOptionsFlow(OptionsFlowWithReload)`)

| Step | Type | Purpose |
|---|---|---|
| `init` | menu | connection, polling, entities, bridge, debug |
| `connection` | form | address, port, both tokens, HA URL; re-validates on submit |
| `polling` | form | update interval, both timeouts, retries |
| `entities` | form | five entity group switches |
| `bridge` | menu | settings, callbacks, re-register |
| `bridge_settings` | form | `enable_callback` |
| `bridge_callbacks` | form | lists callbacks, optional deletion by URL |
| `bridge_reregister` | form | performs re-registration, shows the result |
| `debug` | form | `debug_logging` |

Implementation notes:

* `config_entry` is a read-only property - the class therefore has no `__init__`
  assigning it (this is what broke the upstream handler).
* Every successful step calls `async_create_entry(title="", data=self._store(**changed))`
  where `_store` merges the change into the complete options set.
* `OptionsFlowWithReload` reloads the entry, so no config entry update listener
  exists (the two mechanisms must not be combined).
* `bridge_reregister` performs its action on first render and returns to the
  `bridge` menu when the form is submitted again.

---

## 11. Lifecycle

```mermaid
sequenceDiagram
    participant HA as Home Assistant
    participant I as Integration
    HA->>I: async_setup_entry
    I->>I: build merged config, create coordinator
    I->>I: async_config_entry_first_refresh
    I->>I: async_register_devices
    I->>I: apply debug logging option
    I->>I: forward platforms (lock, button, sensor, binary_sensor, switch, select)
    HA->>I: async_unload_entry
    I->>I: unload platforms
    I->>I: unregister webhook, remove bridge callback
    I->>I: reset debug logging
```

`async_setup` registers the services once per Home Assistant run; the handlers
resolve the config entry through `async_extract_config_entry_ids` and therefore
work with device targets.

---

## 12. Diagnostics

`async_get_config_entry_diagnostics` returns:

| Section | Content |
|---|---|
| `entry` | data and options with `token`/`web_token` redacted, title, version |
| `connection` | bridge host, port, bridge/web configured flags, `use_hashed_token`, callback URL, callback enabled/registered |
| `bridge_info` | `/info` response without the callback list |
| `devices` | per device: id, name, type, firmware, last known state, whether authorizations exist, bridge scan info |

---

## 13. Error handling

| Situation | Behaviour | User impact |
|---|---|---|
| Bridge request fails | Warning, Web API data still used | Entities stay available |
| Web API request fails | Warning, bridge data still used | Entities stay available |
| Both fail, previous data exists | Previous data returned | Values freeze, no unavailable state |
| Both fail, no data at all | `UpdateFailed` | Entities unavailable, coordinator retries |
| Unknown enum value | Fallback default | No setup failure |
| Missing parent device for a link | Link omitted | No device tree entry, no exception |
| No internal URL | Setup continues, callback skipped | Warning + polling only |
| Callback slots exhausted | Warning, callback not registered | `callback_set` off, polling only |
| Action without bridge or web token | `HomeAssistantError` | Service call fails visibly |
| Token invalid after setup | Home Assistant reauth flow | Notification, credentials can be updated |
| Config section update without web token | `HomeAssistantError` | Clear message instead of a 401 |

---

## 14. Tests and CI

```bash
python -m venv .venv && . .venv/bin/activate   # or .venv\Scripts\activate on Windows
pip install pytest
python -m pytest tests -q                       # 21 tests, no HA required
ruff check --select F,E9,B custom_components/nuki_lock tests
```

`tests/conftest.py` loads `constants.py`, `util.py` and `states.py` directly from
disk, bypassing the HA-dependent package `__init__.py`. Covered areas:

* tolerant enum parsing (unknown protocol values never raise)
* Web API id calculation (`deviceType` high half)
* hashed bridge query (exact sha256 of `ts,rnr,token`)
* webhook merge semantics (new keys are added, bookkeeping keys ignored)
* state enum values, string formatting, action groups

CI (`.github/workflows/`): `hassfest.yml`, `validate-hacs.yml`, `tests.yml`
(pytest on Python 3.12 and 3.13).

---

## 15. Extension guide

### Add an option

1. Add the key to `constants.py` (`CONF_*`, `OPTIONS_DEFAULTS`, range if needed).
2. Add it to the matching options step in `config_flow.py`.
3. Add the label to `strings.json` and `translations/*.json`.
4. Read it via `coordinator.option(CONF_...)` - never read `entry.options`
   directly in entities.
5. Document it in the [Configuration](Configuration) page.

### Add an entity

1. Create the class in the platform module, derive from `NukiEntity`
   (or `NukiBridge` for bridge entities).
2. Call `set_id(prefix, suffix)` and `set_name(name)` in `__init__` - the unique
   ID and entity name follow automatically.
3. Implement `native_value` (sensors), `is_on` (binary sensors) or the action
   method; use `parse_enum` for all protocol values.
4. Register it in the platform's `async_setup_entry`, gated by the matching
   option if it is optional.
5. Add it to the entity tables in [Entities and Services](Entities-and-Services).

### Add a service

1. Register it in `async_setup` (README and wiki) using
   `_register_coordinator_service`.
2. Describe it in `services.yaml` with a `device_id` field (`selector.device`
   with `integration: nuki_lock`); do **not** use a `device` filter on `target`
   - hassfest rejects it since HA 2026.9 (ADR-011).
3. Implement the coroutine on `NukiCoordinator`.

---

## 16. Known limitations

| # | Limitation | Reason |
|---|---|---|
| L1 | Entity names are not localised | Entity IDs must stay stable (ADR-002/ADR-008) - flow strings are translated |
| L2 | `iot_class` is `local_polling` although push updates are used | No single iot_class covers hybrid mode |
| L3 | The pre-2026.9 `via_device` fallback is not covered by an automated runtime test | Only verifiable on an older Home Assistant instance |
| L4 | The bridge supports at most 3 callbacks | Vendor limitation, surfaced in the options flow |
| L5 | Web API state can lag behind the physical lock | Cloud behaviour, mitigated by bridge push updates |
| L6 | Continuous mode on the opener is modelled as a switch with no automatic timeout | Matches the Nuki app behaviour; automations should turn it off explicitly |

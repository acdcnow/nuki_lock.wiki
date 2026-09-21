# Configuration

All settings are managed through the UI. `configuration.yaml` is **not** used by
this integration - the only YAML you may need is for scripts or automations.

## Config entry data (set once during setup)

| Key | Description |
|---|---|
| `address` | Nuki Bridge hostname or IP address |
| `bridge_port` | Nuki Bridge port (default `8080`) |
| `token` | Bridge API token |
| `web_token` | Nuki Web API token |
| `hass_url` | Internal Home Assistant URL used for the webhook |
| `name` | Optional entry name |
| `update_seconds` | Polling interval in seconds (default `30`) |
| `use_hashed` | Detected automatically: hardware bridges (`bridgeType == 1`) authenticate with a hashed token |

Entries are protected against duplicates: two entries for the same bridge
(hardware ID) or the same Nuki Web account (set of smartlock IDs) are rejected
with *already configured*.

## Options

**Settings → Devices & Services → Nuki Lock → Configure**

The options flow uses a menu with five sections. Every change reloads the
integration automatically.

### Connection

| Option | Default | Notes |
|---|---|---|
| `address` | - | Bridge hostname/IP; leave empty for Web API only |
| `bridge_port` | 8080 | Custom bridge port |
| `token` | - | Bridge API token |
| `web_token` | - | Web API token |
| `hass_url` | detected | Must be the **internal** URL, HTTP, reachable by the bridge |

Validation runs on submit; errors are shown in the dialog (see
[Installation](Installation#step-3---add-the-integration)).

### Polling, timeouts and retries

| Option | Default | Range | Effect |
|---|---|---|---|
| `update_seconds` | 30 | 10 - 3600 | Web API / bridge polling interval |
| `bridge_timeout` | 10 | 5 - 120 | Timeout for every bridge request in seconds |
| `web_timeout` | 15 | 5 - 120 | Timeout for every Web API request in seconds |
| `retries` | 2 | 0 - 5 | Retries per failed request (network errors and HTTP 5xx) |

A Nuki Bridge additionally pushes changes to Home Assistant, so the polling
interval mainly affects the Web API data (authorizations, log entries).

### Entities to create

| Option | Default | Controls |
|---|---|---|
| `enable_web_auth` | on | `switch.nuki_*_authorization_*` entities |
| `enable_extra_sensors` | on | battery, charging, keypad battery, door sensor/state entities |
| `enable_last_log` | on | `sensor.nuki_*_last_log`, `sensor.nuki_*_last_unlock_user`, `binary_sensor.nuki_*_lock_and_go` |
| `enable_rssi` | on | `sensor.nuki_*_rssi` (bridge only) |
| `enable_opener_switches` | on | `switch.nuki_*_continuous_mode` and the ring suppression switches/select |

Core entities (lock, open button, locked/door binary sensors, door security
state, firmware version) are always created. Disabled groups can be re-enabled
at any time.

### Bridge callbacks

| Entry | Purpose |
|---|---|
| *Enable or disable the callback* | `enable_callback` - controls webhook registration and push updates |
| *Show and delete registered callbacks* | Lists all callbacks stored on the bridge and deletes one by URL |
| *Re-register the callback now* | Registers the webhook again (same as the `nuki_lock.bridge_update_callback` service) |

The bridge stores at most three callbacks. Unlike older versions of this
integration, foreign callbacks are **never** deleted automatically - only our
own webhook is added or removed.

### Debug logging

| Option | Default | Effect |
|---|---|---|
| `debug_logging` | off | Sets `custom_components.nuki_lock` to `DEBUG` level, reverted on unload |

This replaces the manual `logger:` entry in `configuration.yaml` and is applied
and reverted automatically.

## Options and reload behaviour

```mermaid
flowchart LR
    OPT["Options flow"] --> SAVE["async_create_entry"]
    SAVE --> RELOAD["OptionsFlowWithReload<br/>reloads the config entry"]
    RELOAD --> SETUP["async_setup_entry"]
    SETUP --> FIRST["async_config_entry_first_refresh"]
    FIRST --> DEV["async_register_devices"]
    DEV --> PLAT["forward platforms"]
    PLAT --> DEBUG["apply debug logging option"]
```

Because the flow reloads the entry, no manual *Reload* is required.

## Grouping in the UI

The integration sets diagnostic entity categories, so *Settings → Devices &
Services → Nuki Lock → Entities* shows two groups:

* **Controls / sensors**: `lock`, `button.open`, `binary_sensor.door_open`,
  `binary_sensor.locked`, `sensor.door_security_state`
* **Diagnostic**: battery, charging, RSSI, firmware, state, last log and all
  authorization switches

## Example: script with a custom action

```yaml
# Unlatch the door (lock.open is available as a button entity as well)
script:
  open_front_door:
    sequence:
      - action: lock.open
        target:
          entity_id: lock.nuki_front_door_lock
```

```yaml
# Lock'n'Go after leaving - uses the execute_action service
script:
  lock_and_go:
    sequence:
      - action: nuki_lock.execute_action
        data:
          action: lock_n_go
        target:
          device_id: 8d159025411a270ecb9024794bc54361
```

```yaml
# Notify when someone rings (opener)
automation:
  - alias: Doorbell notification
    triggers:
      - trigger: state
        entity_id: binary_sensor.nuki_haustur_ring_action
        to: "on"
    actions:
      - action: notify.mobile_app
        data:
          message: "Someone is at the door"
```

## Example: REST call to the bridge (debugging)

```yaml
# Temporarily, only for troubleshooting - tokens end up in the log/recorder
rest_command:
  nuki_bridge_info:
    url: "http://192.168.0.10:8080/info?token=YOUR_TOKEN"
```

Use the diagnostics download instead - it contains the same information with
redacted tokens.

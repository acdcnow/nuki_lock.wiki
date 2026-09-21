# Entities and Services

Entity IDs are derived from the Nuki name of your device. A lock called
*Wohnung* produces `lock.nuki_wohnung_lock`; an opener called *Haustür* produces
`lock.nuki_haustur_lock`.

> The unique IDs of all entities are unchanged since `nuki_ng` 0.5.x
> (`nuki-<deviceId>-<suffix>`), so entity IDs, dashboards and automations keep
> working after the migration. See [Migration from nuki_ng](Migration-from-nuki_ng).

---

## Devices

| Device | Created when | Children |
|---|---|---|
| Nuki Bridge | bridge token configured | bridge sensors and buttons |
| Nuki Smart Lock / Nuki Opener | one per discovered device | lock, button, sensors, switches |
| Nuki Web API | web token configured | one per lock, holding the authorization switches |

Device hierarchy (Home Assistant device registry):

```mermaid
flowchart TD
    BR["Nuki Bridge<br/>identifiers: nuki_lock, hardwareId"]
    LK["Nuki Smart Lock<br/>identifiers: nuki_lock, nukiId"]
    WEB["Nuki Web API<br/>identifiers: nuki_lock, nukiId_web"]
    BR -- via_device_id --> LK
    LK -- via_device_id --> WEB
```

---

## Nuki Bridge entities

| Entity | Type | Description |
|---|---|---|
| `sensor.nuki_bridge_firmware_version` | Diagnostic | Bridge firmware version |
| `sensor.nuki_bridge_wifi_firmware_version` | Diagnostic | WiFi firmware version |
| `binary_sensor.nuki_bridge_connected` | Diagnostic | Bridge is reachable (`serverConnected`) |
| `binary_sensor.nuki_bridge_callback_set` | Diagnostic | On if this integration has a callback registered. Attributes: `callback_url`, `callback#<id>` per registered callback |
| `button.nuki_bridge_reboot` | Config | Reboots the bridge |
| `button.nuki_bridge_firmware_update` | Config | Starts a bridge software update |

---

## Lock and Opener entities

### Control

| Entity | Description |
|---|---|
| `lock.nuki_<name>_lock` | Lock, unlock and unlatch. Attributes: `lock_state`, `lock_mode`, `timestamp`. `lock.open` triggers the unlatch |
| `button.nuki_<name>_open` | One-tap unlatch (lock) or buzz (opener). Added in 0.9.1 |

### Sensors

| Entity | Description |
|---|---|
| `binary_sensor.nuki_<name>_door_open` | Door sensor reports the door as open |
| `binary_sensor.nuki_<name>_locked` | On unless the lock is locked in door mode |
| `sensor.nuki_<name>_door_security_state` | Combined state: *Closed & Locked*, *Closed & Unlocked*, *Open*. Attributes: `lock_state`, `door_state` |
| `binary_sensor.nuki_<name>_lock_and_go` | On if the last action was Lock'n'Go (`lock_n_go`, `lock_n_go_unlatch`). Added in 0.9.1 |

### Diagnostic sensors

| Entity | Description |
|---|---|
| `sensor.nuki_<name>_state` | Protocol level state (locked, unlocking, unlatched, motor blocked, ...) |
| `sensor.nuki_<name>_door_state` | Raw door sensor state incl. calibration states |
| `sensor.nuki_<name>_battery` | Battery charge in percent |
| `binary_sensor.nuki_<name>_battery_critical` | Battery level is critical |
| `binary_sensor.nuki_<name>_battery_charging` | Battery is charging (power pack locks) |
| `binary_sensor.nuki_<name>_keypad_battery_critical` | Keypad battery is critical |
| `sensor.nuki_<name>_firmware_version` | Lock firmware version |
| `sensor.nuki_<name>_rssi` | Signal strength in dBm (bridge only) |
| `sensor.nuki_<name>_last_log` | Name of the last actor. Attributes: `action`, `trigger`, `source`, `timestamp` |
| `sensor.nuki_<name>_last_unlock_user` | Who unlocked last. Attributes: `action`, `timestamp` |
| `binary_sensor.nuki_<name>_ring_action` | Opener: ring detected. Attributes: `timestamp` |

### Configuration switches

| Entity | Requires | Description |
|---|---|---|
| `switch.nuki_<name>_auto_lock` | Web token | Auto lock after closing the door |
| `switch.nuki_<name>_button_enabled` | Web token | Lock button on the device |
| `switch.nuki_<name>_continuous_mode` | Opener | Continuous mode on/off |
| `switch.nuki_<name>_ring_suppression` | Opener | Suppress ring (bit 4) |
| `switch.nuki_<name>_ring_suppression_rto` | Opener | Suppress ring to open (bit 2) |
| `switch.nuki_<name>_ring_suppression_cm` | Opener | Suppress continuous mode (bit 1) |
| `select.nuki_<name>_ring_suppression` | Opener | All combinations as one dropdown (*Off*, *Ring*, *Ring to Open*, *Continuous Mode*, combinations, *On (suppress all)*) |

The three ring suppression switches are disabled by default; the select entity
covers all combinations.

### Nuki Web API switches

One `switch.nuki_<name>_authorization_<name>` per authorization stored in Nuki
Web (keypad, keypad code, account, app). Turning a switch off revokes access
immediately. Attributes: remote allowed, lock count, last active date, type.

---

## Services

All services act on a **device** (Nuki Bridge or a single lock/opener) and are
selected with a device selector. In YAML both styles work - Home Assistant merges
the `target` block into the service data, so the `device_id` field is satisfied
either way.

| Service | Description |
|---|---|
| `lock.lock` | Lock the door / stop ring to open |
| `lock.unlock` | Unlock the door / start ring to open |
| `lock.open` | Unlatch the door / buzz the opener |
| `nuki_lock.bridge_reboot` | Reboot the bridge |
| `nuki_lock.bridge_fwupdate` | Start a bridge software update |
| `nuki_lock.bridge_update_callback` | Re-register the Home Assistant webhook (added in 0.9.1) |
| `nuki_lock.bridge_delete_callback` | Delete a callback URL from the bridge (`callback` field, required) |
| `nuki_lock.execute_action` | Execute an arbitrary action on the selected device |

### Valid `execute_action` values

| Action | Lock | Opener |
|---|---|---|
| `unlock` | Unlock the door | Start ring to open |
| `lock` | Lock the door | Stop ring to open |
| `open` | Unlatch the door | Buzz the door open |
| `lock_n_go` | Lock'n'Go | - |
| `lock_n_go_open` | Lock'n'Go with unlatch | - |
| `activate_rto` / `deactivate_rto` | - | Ring to open |
| `electric_strike_actuation` | - | Electric strike |
| `activate_continuous_mode` / `deactivate_continuous_mode` | - | Continuous mode |

`execute_action` acts on every device behind the selection: pick the bridge
device to run the action on **all** locks, or a single lock/opener device.

### Service examples

```yaml
# Reboot the bridge (target style)
action: nuki_lock.bridge_reboot
target:
  device_id: 8d159025411a270ecb9024794bc54361
```

```yaml
# Re-register the webhook (e.g. after the bridge firmware changed the callback list)
action: nuki_lock.bridge_update_callback
target:
  device_id: 8d159025411a270ecb9024794bc54361
```

```yaml
# Delete a stale callback
action: nuki_lock.bridge_delete_callback
data:
  device_id: 8d159025411a270ecb9024794bc54361
  callback: "http://192.168.0.99:8123/api/webhook/old_hook"
```

```yaml
# Lock'n'Go on a specific lock (device_id as a data field)
action: nuki_lock.execute_action
data:
  device_id: 4ce1a2c3d4e5f60718293a4b5c6d7e8f
  action: lock_n_go
```

```yaml
# Enable ring to open for the next visitor
action: nuki_lock.execute_action
data:
  device_id: 4ce1a2c3d4e5f60718293a4b5c6d7e8f
  action: activate_rto
```

---

## Automation cookbook

### Doorbell notification with ring-to-open

```yaml
automation:
  - alias: Doorbell
    triggers:
      - trigger: state
        entity_id: binary_sensor.nuki_haustur_ring_action
        to: "on"
    actions:
      - action: notify.persistent_notification
        data:
          message: "Doorbell: {{ state_attr('sensor.nuki_haustur_last_log', 'name') }}"
```

### Warn if the door was left unlocked

```yaml
automation:
  - alias: Door unlocked for 10 minutes
    triggers:
      - trigger: state
        entity_id: binary_sensor.nuki_front_door_locked
        to: "on"
        for: "00:10:00"
    actions:
      - action: notify.mobile_app
        data:
          message: "Front door has been unlocked for 10 minutes"
```

### Arm the alarm only after Lock'n'Go

```yaml
automation:
  - alias: Arm alarm on lock and go
    triggers:
      - trigger: state
        entity_id: binary_sensor.nuki_front_door_lock_and_go
        to: "on"
    actions:
      - action: alarm_control_panel.alarm_arm_away
        target:
          entity_id: alarm_control_panel.home
```

### Low battery warning

```yaml
automation:
  - alias: Nuki battery critical
    triggers:
      - trigger: state
        entity_id: binary_sensor.nuki_front_door_battery_critical
        to: "on"
    actions:
      - action: notify.mobile_app
        data:
          message: "Nuki battery is critical"
```

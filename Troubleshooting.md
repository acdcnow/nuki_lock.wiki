# Troubleshooting

## First steps

1. Enable debug logging: **Settings → Devices & Services → Nuki Lock → Configure
   → Debug logging**. This sets `custom_components.nuki_lock` to `DEBUG` and is
   reverted automatically when you disable it or unload the entry.
2. Reproduce the problem.
3. Download diagnostics: **Settings → Devices & Services → Nuki Lock →
   Download diagnostics**. Tokens are redacted automatically.
4. Open an issue at <https://github.com/acdcnow/nuki_lock/issues> and attach
   both files.

---

## Common problems

### `Detected that custom integration ... calls device_registry.async_get_or_create with a deprecated via_device parameter`

Full message:

```text
Detected that custom integration 'nuki_lock' calls `device_registry.async_get_or_create`
with a deprecated `via_device` parameter; use `via_device_id` instead at
custom_components/nuki_lock/switch.py, line 35: async_add_entities(entities).
This will stop working in Home Assistant 2027.8.0
```

This is the warning that version **0.9.1 fixes**. It existed in `nuki_ng` 0.5.x
for two reasons:

* `device_info` used the deprecated `via_device` identifier tuple
* the identifiers `("id", ...)` and `("web_id", ...)` were not a registered
  integration domain, so the referenced parent device did not exist at all

In 0.9.1 devices are registered once during setup and linked with
`via_device_id` (the device registry ID). On Home Assistant versions before the
introduction of `via_device_id`, an automatic fallback keeps the identifier
based link - always pointing at an existing device.

### "Error communicating with the Nuki Bridge"

| Cause | Fix |
|---|---|
| Wrong IP/hostname or port | Check *Options → Connection*; the default port is 8080 |
| Wrong token | Regenerate the token in the Nuki app |
| Bridge not reachable from Home Assistant | Ping the bridge from the HA host, check VLAN/firewall rules |
| Bridge busy (503) | Increase `retries` and `bridge_timeout` in *Options → Polling* |

### "The Nuki Bridge cannot call back into an HTTPS-only Home Assistant instance"

The bridge only supports plain HTTP callbacks. Options:

* Configure only a Web API token (polling mode, no push updates)
* Set the internal Home Assistant URL to an HTTP address and make sure the
  bridge can reach it (`http://<ha-ip>:8123`)
* Use `hass_url` in *Options → Connection* to point at an HTTP address even if
  your external URL is HTTPS

### `All bridge callback slots are in use`

The Nuki Bridge stores at most **three** callbacks. Open *Options → Bridge
callbacks* to see which ones are registered and delete the ones you do not need.
Only our own webhook is ever added or removed automatically.

### Entities become unavailable

| Cause | Fix |
|---|---|
| Request timeouts | Increase `bridge_timeout` / `web_timeout` and `retries` |
| Nuki Web API rate limiting or outage | Reduce entity groups, increase `update_seconds`; transient errors now keep the last known state instead of making everything unavailable |
| Bridge offline | Check `binary_sensor.nuki_bridge_connected` |
| Wrong token after a Nuki password change | HA starts a **reauth** flow - check the notification bell and re-enter the tokens |

### Door sensor reacts slowly

Push updates require a working bridge callback:
`binary_sensor.nuki_bridge_callback_set` must be **on**. If you are using the
Web API only, the state is polled; Nuki Web updates the cloud state with a
delay, which cannot be fixed by the integration. Lower `update_seconds` to 10 as
a workaround.

### No `lock.nuki_*` entity

* The opener/lock is created as its own device - check **Settings → Devices &
  Services → Nuki Lock** for a second device entry
* A new Nuki generation that is not in the Web API device type list is filtered
  out; enable debug logging and check the `web devices:` log line, then report
  the device type on GitHub

### Ring action is not reported

* `binary_sensor.nuki_<name>_ring_action` requires an opener and push updates
  from the bridge (or a fast polling interval). Ring actions reported by the
  webhook are now added to the state even if the polling result did not contain
  the key (fixed in 0.9.1, upstream issue #82)
* The entity turns off again automatically about 5 seconds after the ring

### Unknown entity state values

Nuki firmware adds new numeric states regularly. Since 0.9.1 unknown values
never raise an error - they fall back to a defined default (`Unknown`,
`Undefined`). If you see such a value and want it mapped properly, open an issue
with the numeric code from the debug log.

---

## Log analysis

| Log line | Meaning |
|---|---|
| `Bridge API request failed: ...` | The bridge did not answer; polling continues with Web API data |
| `Nuki Web API request failed: ...` | Web API unavailable/rate limited; bridge data is still used |
| `No device data received, keeping last known state` | Both APIs failed; entities keep their last values |
| `Failed to update callback ...` | The webhook could not be registered - see callback sections above |
| `No internal Home Assistant URL available ...` | Set `hass_url` in *Options → Connection* |
| `Debug logging for custom_components.nuki_lock enabled` | Debug logging is active |

---

## Reverting to `nuki_ng`

See [Migration from nuki_ng](Migration-from-nuki_ng#rolling-back).

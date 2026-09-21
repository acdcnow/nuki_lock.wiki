# Migration from nuki_ng

Version **0.9.1** renames the integration from `nuki_ng` to `nuki_lock`.
Home Assistant identifies an integration by its **domain**, so the config entry
of the old integration cannot be migrated automatically - it has to be replaced
once.

## What changes

| Item | Before (`nuki_ng` 0.5.x) | After (`nuki_lock` 0.9.1) |
|---|---|---|
| Domain / folder | `nuki_ng` | `nuki_lock` |
| Integration name | Nuki Lock | Nuki Lock |
| Services | `nuki_ng.bridge_reboot`, `nuki_ng.bridge_fwupdate`, `nuki_ng.bridge_delete_callback`, `nuki_ng.execute_action` | `nuki_lock.*` (plus new `nuki_lock.bridge_update_callback`) |
| Service target | `target.device.integration` filter | `device_id` field with a device selector (a `target` block still works) |
| Documentation / issues link | `kvj/hass_nuki_ng` | `acdcnow/nuki_lock` |
| Unique IDs | `nuki-<deviceId>-<suffix>` | **unchanged** |
| Entity names | `Nuki <name> <suffix>` | **unchanged** |
| HACS repository | `kvj/hass_nuki_ng` | `acdcnow/nuki_lock` |

Because unique IDs and entity names stay the same, Home Assistant re-creates
the entities with the **same entity IDs** after you re-add the integration.

---

## Step by step

### 1. Note what you have

* Open **Settings → Devices & Services → Nuki Lock (nuki_ng)**
* Note the entity IDs (or simply export a snapshot of your dashboards)
* Note your tokens: Bridge API token, Web API token

### 2. Remove the old integration

**Settings → Devices & Services → Nuki Lock → Delete**

This removes the config entry, its devices and entities. The webhook callback is
removed from the bridge during unload. Entity IDs become free again and will be
reused in step 4.

### 3. Install `nuki_lock` 0.9.1

* HACS: remove the custom repository `kvj/hass_nuki_ng` (optional) and add
  `https://github.com/acdcnow/nuki_lock` as **Integration**, then install
* Manual: replace `custom_components/nuki_ng` with `custom_components/nuki_lock`
* Restart Home Assistant

> Never keep both integrations installed at the same time - two active
> integrations would fight over the webhook callback.

### 4. Add the integration again

**Settings → Devices & Services → Add Integration → Nuki Lock**

Enter the same tokens. The dialog validates them before the entry is created.

### 5. Verify

| Check | Expected |
|---|---|
| `lock.nuki_<name>_lock` | Present with the same entity ID as before |
| Dashboards / automations | Work unchanged |
| `binary_sensor.nuki_bridge_callback_set` | On (push updates active) |
| Log | No more `via_device` deprecation warning |

### 6. Update service calls

If you used `nuki_ng.*` services in scripts, automations or Node-RED, rename them
and select the device with `device_id`:

```yaml
# before
- action: nuki_ng.bridge_reboot
  target:
    device_id: 8d159025411a270ecb9024794bc54361
- action: nuki_ng.execute_action
  data:
    action: lock_n_go
  target:
    device_id: 4ce1a2c3d4e5f60718293a4b5c6d7e8f

# after
- action: nuki_lock.bridge_reboot
  target:
    device_id: 8d159025411a270ecb9024794bc54361
- action: nuki_lock.execute_action
  data:
    device_id: 4ce1a2c3d4e5f60718293a4b5c6d7e8f
    action: lock_n_go
```

Details of every action value: [Entities and Services](Entities-and-Services#valid-execute_action-values).

### 7. Clean up (optional)

* **Settings → Devices & Services → Nuki Lock → Entities**: enable entities that
  are now created disabled (the three ring suppression bit switches)
* Old orphaned devices (`("id", ...)`, `("web_id", ...)` identifiers) are
  removed together with the old config entry; if one is left behind, delete it
  manually on the device page (three-dot menu → *Delete*)
* Check *Options* and adjust the new settings to your liking
  ([Configuration](Configuration#options))

---

## Rolling back

1. Delete the `nuki_lock` entry
2. Re-install `nuki_ng` 0.5.x (HACS custom repository `kvj/hass_nuki_ng`)
3. Re-add the integration

The `via_device` deprecation warning will be back - it is harmless until Home
Assistant 2027.8, where the parameter stops working.

---

## Why the rename?

* The integration lives in the fork `acdcnow/nuki_lock`; `nuki_ng` was the
  upstream name and pointed users to the upstream issue tracker
* A distinct domain prevents confusion with the built-in `nuki` core
  integration and makes support requests traceable
* Unique IDs were deliberately kept so that migration stays painless

Details and the full decision log:
[Architecture Concept Document](Architecture-Concept-Document#11-decision-log).

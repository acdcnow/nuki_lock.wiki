# Installation

## Prerequisites

| Requirement | Details |
|---|---|
| Home Assistant | 2025.1 or newer (verified with 2026.9.3) |
| Nuki Bridge | optional, but recommended. Firmware with the HTTP API enabled (developer mode), token 6-20 characters |
| Nuki Web API | optional. Required for authorizations, last-log sensors and settings switches |
| Network | The bridge must reach Home Assistant over **HTTP** (not HTTPS only) for push updates |

You need at least one of *Bridge API token* or *Web API token*.

---

## Step 1 - Install the integration

### Option A: HACS (recommended)

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=acdcnow&repository=nuki_lock&category=integration)

1. Open **HACS → Integrations**
2. Three-dot menu (top right) → **Custom repositories**
3. Repository: `https://github.com/acdcnow/nuki_lock`, category: **Integration**
4. Add, then search for **Nuki Lock** and install it
5. Restart Home Assistant

### Option B: manual

1. Download the repository (or a release archive)
2. Copy the folder `custom_components/nuki_lock` to `<config>/custom_components/nuki_lock`
3. Restart Home Assistant

The resulting layout must be:

```text
<config>/custom_components/nuki_lock/__init__.py
<config>/custom_components/nuki_lock/manifest.json
<config>/custom_components/nuki_lock/nuki.py
...
```

---

## Step 2 - Collect your tokens

### Bridge API token (local)

1. Open the Nuki app → **Manage my devices** → select your **Bridge**
2. Enable **HTTP API** and note the **port** (default `8080`)
3. Note the **token** shown in the app

> The Home Assistant [Nuki documentation](https://www.home-assistant.io/integrations/nuki/)
> describes the same procedure. The token must be 6-20 characters long, even
> though the app accepts longer ones.

### Web API token (cloud)

1. Activate **Nuki Web** in the Nuki app
2. Log in at <https://web.nuki.io/> and open the **API** page
3. Click **Generate API token**, give it a name, save
4. Copy the token - it is displayed only once

---

## Step 3 - Add the integration

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=nuki_lock)

1. **Settings → Devices & Services → Add Integration**
2. Search for **Nuki Lock** - *not* the built-in **Nuki** integration
3. The dialog is pre-filled with the discovered bridge address and the internal
   Home Assistant URL
4. Enter the token(s) and optionally a custom entry name and polling interval
5. Submit

While submitting, the integration validates the credentials against the bridge
and/or the Web API. Failures are reported in the form, not only in the log:

| Message | Meaning |
|---|---|
| *Error communicating with the Nuki Bridge* | Address, port or token is wrong, or the bridge is unreachable |
| *Error communicating with the Nuki Web API* | The web token is invalid or Nuki Web is not activated |
| *Either a Bridge token or a Web API token is required* | No token was entered |
| *A bridge address is required when a bridge token is set* | Token without address |
| *The Nuki Bridge cannot call back into an HTTPS-only Home Assistant instance* | Use the Web API token only, or make HA reachable internally via HTTP |

---

## Step 4 - Verify

1. **Settings → Devices & Services → Nuki Lock** shows one device per bridge,
   lock/opener and - with a web token - one *Nuki Web API* device per lock
2. Open the lock device page: you should see the `lock`, `button`, `sensor` and
   `binary_sensor` entities listed in [Entities and Services](Entities-and-Services)
3. With a bridge: check `binary_sensor.nuki_bridge_callback_set` - it must be
   **on**, meaning push updates are active
4. Press the Open button on the device page - the lock should unlatch

### Push updates (bridge)

The integration registers a webhook on the bridge:

```text
http://<home-assistant>:8123/api/webhook/nuki_lock_bridge_hook_<entry_id>
```

Requirements:

* Home Assistant must be reachable from the bridge over HTTP
* The bridge stores **at most 3 callbacks** - free a slot if all are used
  (*Options → Bridge callbacks*)

If push updates are not possible, polling continues to work; only the latency of
door sensor and lock state changes increases.

---

## Uninstall

1. **Settings → Devices & Services → Nuki Lock → Delete**
   The webhook callback is removed from the bridge during unload.
2. Remove the folder `<config>/custom_components/nuki_lock` (HACS: uninstall the
   repository)
3. Restart Home Assistant

If a callback is left behind (for example after an unclean shutdown), delete it
with the `nuki_lock.bridge_delete_callback` service or the options flow.

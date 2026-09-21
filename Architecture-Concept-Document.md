# Architecture Concept Document (ACD)

**Project:** `nuki_lock` - advanced Nuki integration for Home Assistant
**Version:** 0.9.1
**Status:** released
**Baseline:** Home Assistant core 2026.9.3, Python 3.13+
**Related documents:** [Software Design Document (SDD)](Software-Design-Document),
[Configuration](Configuration), [Entities and Services](Entities-and-Services)

---

## 1. Purpose and scope

The integration connects Nuki Smart Locks, Nuki Openers and Nuki Bridges to Home
Assistant. It deliberately goes beyond the built-in `nuki` core integration by
supporting three operation modes at once, exposing protocol details as sensors
and providing access control for Nuki Web authorizations.

**In scope**

* Local Nuki Bridge HTTP API (polling, actions, webhook callbacks)
* Nuki Web API (`api.nuki.io`): device list, state, authorizations, log entries,
  configuration updates
* Home Assistant integration surface: config entry, options flow, reauth,
  devices, entities, services, diagnostics

**Out of scope**

* Matter-based Nuki connectivity (covered by Home Assistant's Matter support)
* Nuki Keypad firmware management
* Historical event storage (Home Assistant's recorder is used)

---

## 2. Stakeholders and their concerns

| Stakeholder | Concern | Addressed by |
|---|---|---|
| End user | Reliable lock state, low latency, no YAML editing | Push updates, options flow, entity defaults |
| End user | Privacy: tokens must not leak into logs/diagnostics | Redaction, no tokens in URLs logged, diagnostics redaction |
| Maintainer | Upstream compatibility, clear deprecation handling | `compat.py`, hassfest/HACS CI, ADR log |
| Reviewer | Traceable design decisions | This document, SDD, decision log |
| Home Assistant core | Integration quality rules | Manifest hygiene, typed options, lifecycle correctness |

---

## 3. Goals and non-goals

### Goals

| # | Goal | Verification |
|---|---|---|
| G1 | No deprecated Home Assistant API usage; no deprecation warnings in HA 2026.9 logs | Verified against core 2026.9.3 source |
| G2 | Devices and entities survive the domain rename (dashboards keep working) | Unique IDs and entity names unchanged |
| G3 | Every setting changeable after setup, without editing YAML | Options flow with five sections, auto reload |
| G4 | Push updates instead of polling only, when a bridge is available | Webhook callback registration, `binary_sensor.*_callback_set` |
| G5 | Extensible compatibility window (2025.1+ with graceful degradation) | Feature detection in `compat.py` |
| G6 | Testable core logic without a Home Assistant installation | `tests/` with pytest, pure modules |

### Non-goals

* Implementing a second transport for Matter
* Providing a web UI beyond the standard config/options flows
* Replacing Nuki Web: authorizations are managed by Nuki, this integration only
  toggles them and mirrors the state

---

## 4. System context

```mermaid
flowchart TB
    USER["User<br/>Home Assistant UI, automations"]
    subgraph HA [Home Assistant instance]
        CFG["Nuki Lock integration<br/>config entry, coordinator"]
        REC["Recorder / dashboards"]
        CFG --- REC
    end
    subgraph LAN [Local network]
        BR["Nuki Bridge<br/>HTTP API, port 8080"]
        DEV["Smart Lock / Opener<br/>Bluetooth"]
        BR --- DEV
    end
    subgraph CLOUD [Nuki cloud]
        WAPI["Nuki Web API<br/>api.nuki.io"]
    end
    USER -- "entities, services, options" --> CFG
    CFG -- "GET /info, /list, /lockAction" --> BR
    BR -- "POST webhook (push)" --> CFG
    CFG <-- "REST /smartlock, /log, /auth" --> WAPI
```

The integration talks to the bridge over plain HTTP inside the LAN and to the
Nuki Web API over HTTPS. It never communicates with the lock directly - the
bridge or Nuki Web is always the mediator.

---

## 5. Constraints

### 5.1 External constraints

| ID | Constraint | Consequence |
|---|---|---|
| C1 | The bridge supports **plain HTTP only** for callbacks | An HTTPS-only Home Assistant instance cannot receive push updates; polling is the fallback |
| C2 | The bridge stores **at most 3 callbacks** | Callbacks must be managed, not deleted blindly; the options flow lists and deletes them explicitly |
| C3 | The bridge has one fixed port per configuration (default 8080) | Port is a configurable option |
| C4 | Hardware bridges require a **hashed** token, software bridges a plain token | `use_hashed` is detected during setup and stored in the entry |
| C5 | The Web API is rate limited and eventually consistent | Requests are retried with backoff, last known state is kept, polling interval is configurable (10-3600 s) |
| C6 | Nuki adds numeric protocol states without notice | All enum parsing must be failure tolerant |

### 5.2 Platform constraints (Home Assistant)

| ID | Constraint | Consequence |
|---|---|---|
| P1 | Devices must be identified by `(domain, identifier)`; parents are referenced by `via_device_id` (device registry ID) | Devices are registered before platforms are forwarded |
| P2 | `via_device` stops working in HA 2027.8 | Deprecated parameter is gone from the code base, see [SDD §9](Software-Design-Document) |
| P3 | `OptionsFlow.config_entry` is read-only since 2025.1 | The options flow must not touch `config_entry` in `__init__` |
| P4 | `OptionsFlowWithReload` must not be combined with config entry update listeners | Reload is done exclusively by the flow class |
| P5 | Entity registry entries are removed when a config entry is deleted | Migration relies on stable unique IDs, not on entity IDs |
| P6 | `SensorEntity.state` is `@final` | Sensors implement `native_value` |
| P7 | A config entry's domain is immutable | The rename requires a one-time re-add of the integration |
| P8 | `services.yaml` must not filter devices on `target` (HA 2026.9) | Device scoped services declare a `device_id` field with a device selector |
| P9 | Integrations with `async_setup` must define `CONFIG_SCHEMA` | `cv.config_entry_only_config_schema(DOMAIN)` |

---

## 6. Solution overview

### 6.1 Building blocks

```mermaid
flowchart LR
    subgraph Entry [Config entry nuki_lock]
        DATA["data: address, port, tokens, use_hashed"]
        OPTS["options: polling, timeouts, entity groups, callback, debug"]
    end
    subgraph Runtime [Runtime objects]
        CO["NukiCoordinator<br/>DataUpdateCoordinator"]
        API["NukiInterface<br/>HTTP access"]
        REG["Device registry entries"]
    end
    subgraph Platforms [Entity platforms]
        P1["lock, button"]
        P2["sensor, binary_sensor"]
        P3["switch, select"]
    end
    DATA --> CO
    OPTS --> CO
    CO --> API
    CO --> REG
    REG --> Platforms
    CO --> Platforms
```

| Block | Responsibility |
|---|---|
| Config entry | Immutable identity (domain, entry_id) plus data and options |
| `NukiCoordinator` | Polling, webhook handling, device registry bookkeeping, data access for entities, actions |
| `NukiInterface` | Stateless HTTP layer for bridge and Web API (URL, auth, retries, timeouts) |
| Device registry entries | One bridge device, one device per lock/opener, one Web API device per lock |
| Entity platforms | Presentation only - all logic lives in coordinator/interface |

### 6.2 Runtime view - polling

```mermaid
sequenceDiagram
    participant C as NukiCoordinator
    participant B as Nuki Bridge
    participant W as Nuki Web API
    C->>B: GET /info (bridge info, callbacks)
    C->>B: GET /callback/list and callback/add when needed
    C->>B: GET /list (device list, last known state)
    C->>W: GET /smartlock (state, config, advanced config)
    C->>W: GET /smartlock/{id}/auth (authorizations)
    C->>W: GET /smartlock/{id}/log (last log, last unlock)
    B-->>C: JSON per request
    W-->>C: JSON per request
    C->>C: merge into data.devices, keep previous values on partial failure
    C-->>C: async_set_updated_data, entities update
```

### 6.3 Runtime view - push updates

```mermaid
sequenceDiagram
    participant B as Nuki Bridge
    participant H as HA webhook endpoint
    participant C as NukiCoordinator
    participant E as Entities
    B->>H: POST /api/webhook/nuki_lock_bridge_hook_{entry_id}
    H->>C: handler with JSON body
    C->>C: merge payload keys into lastKnownState
    C->>E: async_set_updated_data
    Note over C,E: ringactionState resets to false after 5 seconds
```

### 6.4 Deployment view

| Path | Content |
|---|---|
| `<config>/custom_components/nuki_lock/` | Integration (HACS or manual install) |
| `.storage/core.config_entries` | Config entry data (tokens) and options |
| `.storage/core.device_registry` | Bridge / lock / Web API devices |
| `<config>/home-assistant.log` | Warnings and (optionally) debug logs |

---

## 7. Security concept

| Aspect | Measure |
|---|---|
| Token storage | Tokens live in the config entry; they are never written to logs in full |
| Token in URL | The bridge API requires the token as query parameter; URLs are not logged by default, debug logs of `requests` would show them - `debug_logging` only enables the integration loggers |
| Diagnostics | `async_get_config_entry_diagnostics` redacts `token` and `web_token` |
| Webhook | Registered with `domain=nuki_lock`, `local_only=True` (not reachable from outside the local network) and a random `entry_id` in the URL |
| Callback hygiene | Only the integration's own callback is added/removed; foreign callbacks are never deleted automatically |
| Authorizations | Toggling a Web API authorization revokes/grants access immediately - a deliberate, documented behaviour |
| Transport | Local bridge traffic is HTTP (constraint C1); Web API traffic is HTTPS |

---

## 8. Reliability and observability concept

| Concern | Measure |
|---|---|
| Network hiccups | Configurable retries (0-5) and timeouts, plus keeping the last known state instead of marking all entities unavailable |
| Bridge offline | Bridge requests fail independently; Web API data is still used |
| Web API outage | Bridge data (and push updates) still work |
| Both unavailable | The previous data set is returned, entities stay at their last values, a warning is logged |
| Unknown enum values | Fallback defaults, no exceptions in entity properties |
| Missing internal URL | Setup continues; callback registration is skipped with a clear warning |
| Diagnosability | Log levels per subsystem, diagnostics download, `callback_registered` flag |
| Ring action visibility | Webhook-only keys are added to the state, the binary sensor resets after 5 s |

---

## 9. Compatibility concept

The supported Home Assistant window starts at **2025.1**. Because some APIs
differ between versions, a thin compatibility layer (`compat.py`) detects the
actual capability at import time instead of comparing version strings.

```mermaid
flowchart LR
    Q{"Does async_get_or_create<br/>accept via_device_id?"}
    Q -- yes --> A["link with via_device_id<br/>HA 2026.9 and later"]
    Q -- no --> B["link with via_device<br/>identifier of the eagerly<br/>registered parent device"]
```

| Feature | Since | Fallback |
|---|---|---|
| `via_device_id` | HA 2026.9 | Identifier based `via_device` pointing at an existing device |
| `OptionsFlow.config_entry` property | HA 2025.1 | Minimum supported version, no fallback needed |
| `OptionsFlowWithReload` | HA 2024.11 | Minimum supported version |
| `ConfigEntry.runtime_data` | HA 2024.4 | Minimum supported version |
| Device registry child API | not used | - |

Deprecation handling: no deprecated parameter is passed on purpose. If Home
Assistant announces a removal, this document's decision log and `compat.py` are
the places to react.

---

## 10. Non-functional requirements

| ID | Requirement | Target | Implementation |
|---|---|---|---|
| NFR1 | Lock state latency with bridge | < 2 s | Webhook push, 5 s ring reset |
| NFR2 | Lock state latency without bridge | polling interval | `update_seconds` 10-3600 s |
| NFR3 | Avoid entity flooding | user selectable | Five entity group options |
| NFR4 | Recover from transient outages | no unavailable entities for single failures | Retries + last known state |
| NFR5 | Setup must not fail on missing URL | always set up | Guarded `get_url` |
| NFR6 | Token confidentiality | no token in diagnostics | Redaction |
| NFR7 | Testability without HA | unit tests run standalone | Pure `states.py`/`util.py` modules |
| NFR8 | Configuration changes without restart | reload on change | OptionsFlowWithReload |
| NFR9 | Localisation | 5 languages | `strings.json` + `translations/` (en, de, es, fr, pt-BR) |

---

## 11. Decision log

| ID | Decision | Rationale | Consequences |
|---|---|---|---|
| ADR-001 | Rename domain/folder to `nuki_lock` | Fork identity, correct issue tracker, no confusion with core `nuki` | One-time re-add of the config entry ([migration guide](Migration-from-nuki_ng)) |
| ADR-002 | Keep unique ID scheme (`nuki-<deviceId>-<suffix>`) and entity names | Preserve entity IDs, dashboards and automations | Legacy naming cannot be changed without breaking users |
| ADR-003 | Link devices with `via_device_id`, detected at runtime | Required by HA, removal of `via_device` in 2027.8 | Small compatibility shim, no version comparison |
| ADR-004 | Register all devices eagerly in `async_setup_entry` | `via_device_id` must reference an existing device | Deterministic device tree, independent of platform ordering |
| ADR-005 | Options flow based on `OptionsFlowWithReload` | Reload without extra listener code; P4 prohibits both | All option changes reload the entry (documented) |
| ADR-006 | Never delete foreign bridge callbacks | Upstream deleted all callbacks and re-added three, destroying user callbacks | Callback management becomes an explicit user action |
| ADR-007 | Keep pure logic in `states.py`/`util.py` | Testable without Home Assistant, protects enum parsing | Slight duplication of small helpers is accepted |
| ADR-008 | Keep legacy entity names (no `translation_key`) | Entity IDs stay stable (ADR-002) | Entity names are English only; localisation covers flows |
| ADR-009 | Target HA 2025.1+ with capability detection | Broad compatibility for a community integration | Fallback code paths must be maintained |
| ADR-010 | Web API devices per lock, hanging off the lock device | Mirrors upstream semantics, keeps authorizations grouped | One extra device per lock instead of a single shared device |
| ADR-011 | Device-scoped services use a `device_id` field with a device selector instead of `target.device.integration` | hassfest rejects device filters on `target` in HA 2026.9 ("use a device selector instead") | Users select a device in the UI; `target` still works because Home Assistant merges it into the service data |
| ADR-012 | Ship the upstream `nuki_ng` brand assets locally (copied from the Home Assistant brands repository) | HA resolves brand assets by domain and `nuki_lock` is not listed in the brands repo; users see the unchanged icon | Trademark use must be respected (documented in `brand/README.md`); alternatively submit the assets to the brands repo for `nuki_lock` |

---

## 12. Risks and open points

| ID | Risk | Impact | Mitigation |
|---|---|---|---|
| R1 | Fallback path for HA < 2026.9 is not covered by an automated runtime test | Medium | The path only passes an identifier tuple that provably exists; manual test required on an older HA |
| R2 | No live Home Assistant test in CI (only static analysis + unit tests) | Medium | hassfest + HACS validation in CI, manual checklist in this document |
| R3 | New Nuki generations (device types) or protocol states | Medium | Tolerant enum parsing, device type lists in `constants.py`, debug logging |
| R4 | Rate limiting of the Web API with many devices | Low | Configurable interval, entity group options, retries |
| R5 | `iot_class` is `local_polling` although push updates are used | Low | Documented; `local_push` alone would be wrong for the Web API mode |
| R6 | Entity name localisation missing (ADR-008) | Low | Accepted trade-off, documented |

---

## 13. Verification

| Level | Method | Status |
|---|---|---|
| Syntax | `python -m compileall` | passed |
| Static analysis | `ruff check --select F,E9,B` | passed, no findings |
| Unit tests | `python -m pytest tests -q` | 21 passed |
| API compliance | Manual review against core 2026.9.3 sources (`device_registry.py`, `config_entries.py`, `helpers/entity.py`, `components/*`) | passed |
| Manifest / HACS | hassfest and HACS validation workflows | active in CI || Functional | Manual checklist on a real installation (bridge and Web API mode) | see Release Notes |

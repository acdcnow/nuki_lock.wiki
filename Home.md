# Nuki Lock - wiki

Advanced Nuki support for Home Assistant: local Nuki Bridge API, Nuki Web API or
both, with push updates, full device information, access control and a complete
options flow.

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-orange.svg?style=flat-square)](https://github.com/hacs/integration)
![Release](https://img.shields.io/github/v/release/acdcnow/nuki_lock?style=flat-square)
![HA](https://img.shields.io/badge/Home%20Assistant-2025.1%2B-blue?style=flat-square)
![Verified](https://img.shields.io/badge/verified-2026.9.3-success?style=flat-square)

Repository: <https://github.com/acdcnow/nuki_lock> · Fork of
[`kvj/hass_nuki_ng`](https://github.com/kvj/hass_nuki_ng) ·
[MIT licensed](https://github.com/acdcnow/nuki_lock/blob/main/LICENSE)

## Start here

| I want to ... | Page |
|---|---|
| Install and set up the integration | [Installation](Installation) |
| Understand every setting | [Configuration](Configuration) |
| See which entities and services exist | [Entities and Services](Entities-and-Services) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Upgrade from `nuki_ng` 0.5.x | [Migration from nuki_ng](Migration-from-nuki_ng) |
| Read the release notes | [Release Notes](Release-Notes) |

## Documentation

| Document | Audience | Content |
|---|---|---|
| [Architecture Concept Document (ACD)](Architecture-Concept-Document) | Users, maintainers, reviewers | Context, goals, constraints, runtime architecture, security, compatibility, decisions |
| [Software Design Document (SDD)](Software-Design-Document) | Developers | Module map, data model, flows, algorithms, error handling, tests |

## Feature overview

```mermaid
flowchart LR
    subgraph Cloud [Nuki Cloud]
        WEB["Nuki Web API<br/>api.nuki.io"]
    end
    subgraph LAN [Local network]
        BRIDGE["Nuki Bridge<br/>HTTP API port 8080"]
        LOCK["Smart Lock / Opener"]
        BRIDGE --- LOCK
    end
    subgraph HAInstance [Home Assistant]
        INT["nuki_lock integration"]
        ENT["Entities, services, diagnostics"]
        INT --- ENT
    end
    INT -- "poll /info, /list, /lockAction" --> BRIDGE
    BRIDGE -- "webhook callback, push" --> INT
    INT <-- "poll /smartlock + web actions" --> WEB
```

* **Modes**: bridge only, Web API only (locks without a bridge) or hybrid
* **Push updates**: automatic webhook registration on the bridge, so door sensor
  and lock state changes arrive without polling delay
* **Access control**: one `switch` per Nuki Web authorization (keypad codes,
  accounts, apps)
* **Opener support**: ring action, ring to open, ring suppression (bits or a
  single select), continuous mode
* **Full configurability**: connection, polling interval, timeouts, retries,
  entity groups, bridge callbacks and debug logging - changes reload the
  integration automatically
* **Observability**: diagnostics download with redacted tokens, plus a Lock'n'Go
  state sensor and a one-tap Open button

## Requirements at a glance

| Requirement | Value |
|---|---|
| Home Assistant | 2025.1 or newer, verified with 2026.9.3 |
| Nuki Bridge firmware | HTTP API enabled (developer mode) |
| Nuki Web API | optional, required for authorizations and last-log sensors |
| Network | Home Assistant must be reachable by the bridge via **HTTP** for push updates |

## Support

* Bug reports and feature requests: <https://github.com/acdcnow/nuki_lock/issues>
* Please include the diagnostics download and debug logs, see
  [Troubleshooting](Troubleshooting)

> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSPlayerState"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CSPlayerState

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 9

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `STATE_ACTIVE` | `0` | `0x00` | - |
| `STATE_WELCOME` | `1` | `0x01` | - |
| `STATE_PICKINGTEAM` | `2` | `0x02` | - |
| `STATE_PICKINGCLASS` | `3` | `0x03` | - |
| `STATE_DEATH_ANIM` | `4` | `0x04` | - |
| `STATE_DEATH_WAIT_FOR_KEY` | `5` | `0x05` | - |
| `STATE_OBSERVER_MODE` | `6` | `0x06` | - |
| `STATE_GUNGAME_RESPAWN` | `7` | `0x07` | - |
| `STATE_DORMANT` | `8` | `0x08` | - |
| `NUM_PLAYER_STATES` | `9` | `0x09` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_CSPlayerPawnBase](/cs2/dumped_data/schema/client/C_CSPlayerPawnBase) | `m_previousPlayerState` | client | - |
| [C\_CSPlayerPawnBase](/cs2/dumped_data/schema/client/C_CSPlayerPawnBase) | `m_iPlayerState` | client | - |
| [CCSPlayerPawnBase](/cs2/dumped_data/schema/server/CCSPlayerPawnBase) | `m_iPlayerState` | server | - |


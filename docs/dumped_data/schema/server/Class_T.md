> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "Class_T"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# Class\_T

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 13

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `CLASS_NONE` | `0` | `0x00` | - |
| `CLASS_PLAYER` | `1` | `0x01` | - |
| `CLASS_PLAYER_ALLY` | `2` | `0x02` | - |
| `CLASS_C4_FOR_RADAR` | `3` | `0x03` | - |
| `CLASS_FOOT_CONTACT_SHADOW` | `4` | `0x04` | - |
| `CLASS_WEAPON` | `5` | `0x05` | - |
| `CLASS_WATER_SPLASHER` | `6` | `0x06` | - |
| `CLASS_HUDMODEL_WEAPON` | `7` | `0x07` | - |
| `CLASS_HUDMODEL_ARMS` | `8` | `0x08` | - |
| `CLASS_HUDMODEL_ADDON` | `9` | `0x09` | - |
| `CLASS_WORLDMODEL_GLOVES` | `10` | `0x0A` | - |
| `CLASS_DOOR` | `11` | `0x0B` | - |
| `CLASS_PLANTED_C4` | `12` | `0x0C` | - |
| `NUM_CLASSIFY_CLASSES` | `13` | `0x0D` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CEnvExplosion](/cs2/dumped_data/schema/server/CEnvExplosion) | `m_iClassIgnore` | server | - |
| [CEnvExplosion](/cs2/dumped_data/schema/server/CEnvExplosion) | `m_iClassIgnore2` | server | - |
| [RelationshipOverride\_t](/cs2/dumped_data/schema/server/RelationshipOverride_t) | `classType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [Class\_T](/deadlock/dumped_data/schema/server/Class_T) | enum | differs |


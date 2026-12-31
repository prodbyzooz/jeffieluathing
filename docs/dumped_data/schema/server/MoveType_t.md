> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MoveType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# MoveType\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 11

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `MOVETYPE_NONE` | `0` | `0x00` | - |
| `MOVETYPE_OBSOLETE` | `1` | `0x01` | - |
| `MOVETYPE_WALK` | `2` | `0x02` | - |
| `MOVETYPE_FLY` | `3` | `0x03` | - |
| `MOVETYPE_FLYGRAVITY` | `4` | `0x04` | - |
| `MOVETYPE_VPHYSICS` | `5` | `0x05` | - |
| `MOVETYPE_MAX_BITS` | `5` | `0x05` | - |
| `MOVETYPE_PUSH` | `6` | `0x06` | - |
| `MOVETYPE_NOCLIP` | `7` | `0x07` | - |
| `MOVETYPE_OBSERVER` | `8` | `0x08` | - |
| `MOVETYPE_LADDER` | `9` | `0x09` | - |
| `MOVETYPE_CUSTOM` | `10` | `0x0A` | - |
| `MOVETYPE_LAST` | `11` | `0x0B` | - |
| `MOVETYPE_INVALID` | `11` | `0x0B` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity) | `m_MoveType` | client | - |
| [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity) | `m_nActualMoveType` | client | - |
| [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) | `m_MoveType` | server | - |
| [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) | `m_nPreviouslySetMoveType` | server | - |
| [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) | `m_nActualMoveType` | server | - |
| [CCSPlayerAnimationState](/cs2/dumped_data/schema/server/CCSPlayerAnimationState) | `m_currentMoveType` | server | - |
| [CScriptItem](/cs2/dumped_data/schema/server/CScriptItem) | `m_MoveTypeOverride` | server | - |
| [lerpdata\_t](/cs2/dumped_data/schema/server/lerpdata_t) | `m_MoveType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [MoveType\_t](/deadlock/dumped_data/schema/server/MoveType_t) | enum | differs |


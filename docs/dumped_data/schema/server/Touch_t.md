> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "Touch_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# Touch\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `touch_none` | `0` | `0x00` | - |
| `touch_player_only` | `1` | `0x01` | - |
| `touch_npc_only` | `2` | `0x02` | - |
| `touch_player_or_npc` | `3` | `0x03` | - |
| `touch_player_or_npc_or_physicsprop` | `4` | `0x04` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CEnvBeam](/cs2/dumped_data/schema/server/CEnvBeam) | `m_TouchType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [Touch\_t](/deadlock/dumped_data/schema/server/Touch_t) | enum | identical |


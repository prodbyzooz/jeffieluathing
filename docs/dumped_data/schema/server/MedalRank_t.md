> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MedalRank_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# MedalRank\_t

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
| `MEDAL_RANK_NONE` | `0` | `0x00` | - |
| `MEDAL_RANK_BRONZE` | `1` | `0x01` | - |
| `MEDAL_RANK_SILVER` | `2` | `0x02` | - |
| `MEDAL_RANK_GOLD` | `3` | `0x03` | - |
| `MEDAL_RANK_COUNT` | `4` | `0x04` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayerController\_InventoryServices](/cs2/dumped_data/schema/client/CCSPlayerController_InventoryServices) | `m_rank` | client | - |
| [CCSPlayerController\_InventoryServices](/cs2/dumped_data/schema/server/CCSPlayerController_InventoryServices) | `m_rank` | server | - |


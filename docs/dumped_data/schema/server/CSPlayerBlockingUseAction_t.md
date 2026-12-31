> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSPlayerBlockingUseAction_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CSPlayerBlockingUseAction\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 7

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `k_CSPlayerBlockingUseAction_None` | `0` | `0x00` | - |
| `k_CSPlayerBlockingUseAction_DefusingDefault` | `1` | `0x01` | - |
| `k_CSPlayerBlockingUseAction_DefusingWithKit` | `2` | `0x02` | - |
| `k_CSPlayerBlockingUseAction_HostageGrabbing` | `3` | `0x03` | - |
| `k_CSPlayerBlockingUseAction_HostageDropping` | `4` | `0x04` | - |
| `k_CSPlayerBlockingUseAction_MapLongUseEntity_Pickup` | `5` | `0x05` | - |
| `k_CSPlayerBlockingUseAction_MapLongUseEntity_Place` | `6` | `0x06` | - |
| `k_CSPlayerBlockingUseAction_MaxCount` | `7` | `0x07` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_CSPlayerPawn](/cs2/dumped_data/schema/client/C_CSPlayerPawn) | `m_iBlockingUseActionInProgress` | client | - |
| [CCSPlayerPawn](/cs2/dumped_data/schema/server/CCSPlayerPawn) | `m_iBlockingUseActionInProgress` | server | - |


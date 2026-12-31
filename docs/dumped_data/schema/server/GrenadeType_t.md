> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "GrenadeType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# GrenadeType\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 5

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `GRENADE_TYPE_EXPLOSIVE` | `0` | `0x00` | - |
| `GRENADE_TYPE_FLASH` | `1` | `0x01` | - |
| `GRENADE_TYPE_FIRE` | `2` | `0x02` | - |
| `GRENADE_TYPE_DECOY` | `3` | `0x03` | - |
| `GRENADE_TYPE_SMOKE` | `4` | `0x04` | - |
| `GRENADE_TYPE_TOTAL` | `5` | `0x05` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CGrenadeTracer](/cs2/dumped_data/schema/client/CGrenadeTracer) | `m_nType` | client | - |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNetworkVelocityVector"
navbar: dynamic
asidebar: hide
---
# CNetworkVelocityVector

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `value.QuantizedVector`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.QuantizedVector](/cs2/api_reference/engine/value#valuequantizedvector) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vecX` | [value.QuantizedFloat](/cs2/api_reference/engine/value#valuequantizedfloat) | 16 (0x10) | - | - | - |
| `m_vecY` | [value.QuantizedFloat](/cs2/api_reference/engine/value#valuequantizedfloat) | 24 (0x18) | - | - | - |
| `m_vecZ` | [value.QuantizedFloat](/cs2/api_reference/engine/value#valuequantizedfloat) | 32 (0x20) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity) | `m_vecServerVelocity` | client | - |
| [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity) | `m_vecVelocity` | client | - |
| [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) | `m_vecVelocity` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CNetworkVelocityVector](/deadlock/dumped_data/schema/server/CNetworkVelocityVector) | class | differs |


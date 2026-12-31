> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNetworkOriginCellCoordQuantizedVector"
navbar: dynamic
asidebar: hide
---
# CNetworkOriginCellCoordQuantizedVector

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `value.QuantizedVector`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.QuantizedVector](/cs2/api_reference/engine/value#valuequantizedvector) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_cellX` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_cellY` | [number](/cs2/api_reference/lua/base#number) | 18 (0x12) | - | - | - |
| `m_cellZ` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_nOutsideWorld` | [number](/cs2/api_reference/lua/base#number) | 22 (0x16) | - | - | - |
| `m_vecX` | [value.QuantizedFloat](/cs2/api_reference/engine/value#valuequantizedfloat) | 24 (0x18) | - | - | - |
| `m_vecY` | [value.QuantizedFloat](/cs2/api_reference/engine/value#valuequantizedfloat) | 32 (0x20) | - | - | - |
| `m_vecZ` | [value.QuantizedFloat](/cs2/api_reference/engine/value#valuequantizedfloat) | 40 (0x28) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CGameSceneNode](/cs2/dumped_data/schema/client/CGameSceneNode) | `m_vecOrigin` | client | - |
| [CGameSceneNode](/cs2/dumped_data/schema/server/CGameSceneNode) | `m_vecOrigin` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CNetworkOriginCellCoordQuantizedVector](/deadlock/dumped_data/schema/server/CNetworkOriginCellCoordQuantizedVector) | class | differs |


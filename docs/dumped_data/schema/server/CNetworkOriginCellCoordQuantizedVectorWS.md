> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNetworkOriginCellCoordQuantizedVectorWS"
navbar: dynamic
asidebar: hide
---
# CNetworkOriginCellCoordQuantizedVectorWS

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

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

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CNetworkOriginCellCoordQuantizedVectorWS](/deadlock/dumped_data/schema/server/CNetworkOriginCellCoordQuantizedVectorWS) | class | differs |


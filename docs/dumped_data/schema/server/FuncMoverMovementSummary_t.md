> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FuncMoverMovementSummary_t"
navbar: dynamic
asidebar: hide
---
# FuncMoverMovementSummary\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `flStartT` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `flEndT` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `nStartNodeIndex` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `nStopNodeIndex` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `nMovementMode` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `nFlags` | [FuncMoverMovementSummaryFlags\_t](/cs2/dumped_data/schema/server/FuncMoverMovementSummaryFlags_t) | 20 (0x14) | - | - | - |
| `nTick` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `hPathMover` | [value.View](/cs2/api_reference/engine/value#valueview) | 28 (0x1C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFuncMover](/cs2/dumped_data/schema/server/CFuncMover) | `m_movementSummary` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [FuncMoverMovementSummary\_t](/deadlock/dumped_data/schema/server/FuncMoverMovementSummary_t) | class | differs |


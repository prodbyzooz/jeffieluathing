> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FuncRotatorRotationSummary_t"
navbar: dynamic
asidebar: hide
---
# FuncRotatorRotationSummary\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `8 (0x08)`
- Size bytes: `8`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `nTick` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `nFlags` | [FuncRotatorRotationSummaryFlags\_t](/cs2/dumped_data/schema/server/FuncRotatorRotationSummaryFlags_t) | 4 (0x04) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFuncRotator](/cs2/dumped_data/schema/server/CFuncRotator) | `m_rotationSummary` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [FuncRotatorRotationSummary\_t](/deadlock/dumped_data/schema/server/FuncRotatorRotationSummary_t) | class | differs |


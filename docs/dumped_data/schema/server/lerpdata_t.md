> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "lerpdata_t"
navbar: dynamic
asidebar: hide
---
# lerpdata\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hEnt` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_MoveType` | [MoveType\_t](/cs2/dumped_data/schema/server/MoveType_t) | 4 (0x04) | - | - | - |
| `m_flStartTime` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_vecStartOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 12 (0x0C) | - | - | - |
| `m_qStartRot` | [Quaternion](/cs2/api_reference/mathlib/quaternion#quaternion-1) | 32 (0x20) | - | - | - |
| `m_nFXIndex` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CTriggerLerpObject](/cs2/dumped_data/schema/server/CTriggerLerpObject) | `m_vecLerpingObjects` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [lerpdata\_t](/deadlock/dumped_data/schema/server/lerpdata_t) | class | differs |


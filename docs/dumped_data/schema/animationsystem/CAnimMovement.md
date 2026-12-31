> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimMovement"
navbar: dynamic
asidebar: hide
---
# CAnimMovement

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `44 (0x2C)`
- Size bytes: `44`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `endframe` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `motionflags` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `v0` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `v1` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `angle` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `vector` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 20 (0x14) | - | - | - |
| `position` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 32 (0x20) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimDesc](/cs2/dumped_data/schema/animationsystem/CAnimDesc) | `m_movementArray` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CAnimMovement](/deadlock/dumped_data/schema/animationsystem/CAnimMovement) | class | differs |


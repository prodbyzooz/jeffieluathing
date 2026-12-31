> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VPhysXBodyPart_t"
navbar: dynamic
asidebar: hide
---
# VPhysXBodyPart\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `152 (0x98)`
- Size bytes: `152`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nFlags` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flMass` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_rnShape` | [VPhysics2ShapeDef\_t](/cs2/dumped_data/schema/modellib/VPhysics2ShapeDef_t) | 8 (0x08) | - | - | - |
| `m_nCollisionAttributeIndex` | [number](/cs2/api_reference/lua/base#number) | 112 (0x70) | - | - | - |
| `m_nReserved` | [number](/cs2/api_reference/lua/base#number) | 114 (0x72) | - | - | - |
| `m_flInertiaScale` | [number](/cs2/api_reference/lua/base#number) | 116 (0x74) | - | - | - |
| `m_flLinearDamping` | [number](/cs2/api_reference/lua/base#number) | 120 (0x78) | - | - | - |
| `m_flAngularDamping` | [number](/cs2/api_reference/lua/base#number) | 124 (0x7C) | - | - | - |
| `m_flLinearDrag` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | - |
| `m_flAngularDrag` | [number](/cs2/api_reference/lua/base#number) | 132 (0x84) | - | - | - |
| `m_bOverrideMassCenter` | [boolean](/cs2/api_reference/lua/base#boolean) | 136 (0x88) | - | - | - |
| `m_vMassCenterOverride` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 140 (0x8C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [VPhysXAggregateData\_t](/cs2/dumped_data/schema/modellib/VPhysXAggregateData_t) | `m_parts` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [VPhysXBodyPart\_t](/deadlock/dumped_data/schema/modellib/VPhysXBodyPart_t) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VPhysXRange_t"
navbar: dynamic
asidebar: hide
---
# VPhysXRange\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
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
| `m_flMin` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flMax` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [VPhysXJoint\_t](/cs2/dumped_data/schema/modellib/VPhysXJoint_t) | `m_LinearLimit` | modellib | - |
| [VPhysXJoint\_t](/cs2/dumped_data/schema/modellib/VPhysXJoint_t) | `m_SwingLimit` | modellib | - |
| [VPhysXJoint\_t](/cs2/dumped_data/schema/modellib/VPhysXJoint_t) | `m_TwistLimit` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [VPhysXRange\_t](/deadlock/dumped_data/schema/modellib/VPhysXRange_t) | class | differs |


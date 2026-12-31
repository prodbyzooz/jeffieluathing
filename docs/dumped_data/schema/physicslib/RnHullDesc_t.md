> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RnHullDesc_t"
navbar: dynamic
asidebar: hide
---
# RnHullDesc\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `272 (0x0110)`
- Size bytes: `272`
- Parent: `RnShapeDesc_t`
- Inherited fields: `6`
- Product: Counter-Strike 2

## Inheritance

- [RnShapeDesc\_t](/cs2/dumped_data/schema/physicslib/RnShapeDesc_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Hull` | [RnHull\_t](/cs2/dumped_data/schema/physicslib/RnHull_t) | 24 (0x18) | - | - | - |

## Inherited Fields From RnShapeDesc\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nCollisionAttributeIndex` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nSurfacePropertyIndex` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_UserFriendlyName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_bUserFriendlyNameSealed` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | - |
| `m_bUserFriendlyNameLong` | [boolean](/cs2/api_reference/lua/base#boolean) | 17 (0x11) | - | - | - |
| `m_nToolMaterialHash` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [VPhysics2ShapeDef\_t](/cs2/dumped_data/schema/modellib/VPhysics2ShapeDef_t) | `m_hulls` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [RnHullDesc\_t](/deadlock/dumped_data/schema/physicslib/RnHullDesc_t) | class | differs |


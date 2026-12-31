> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ModelBoneFlexDriverControl_t"
navbar: dynamic
asidebar: hide
---
# ModelBoneFlexDriverControl\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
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
| `m_nBoneComponent` | [ModelBoneFlexComponent\_t](/cs2/dumped_data/schema/modellib/ModelBoneFlexComponent_t) | 0 (0x00) | - | - | - |
| `m_flexController` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_flexControllerToken` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flMin` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_flMax` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [ModelBoneFlexDriver\_t](/cs2/dumped_data/schema/modellib/ModelBoneFlexDriver_t) | `m_controls` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [ModelBoneFlexDriverControl\_t](/deadlock/dumped_data/schema/modellib/ModelBoneFlexDriverControl_t) | class | differs |


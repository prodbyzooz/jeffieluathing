> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ModelBoneFlexDriver_t"
navbar: dynamic
asidebar: hide
---
# ModelBoneFlexDriver\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_boneName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_boneNameToken` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_controls` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ModelBoneFlexDriverControl\_t](/cs2/dumped_data/schema/modellib/ModelBoneFlexDriverControl_t)&gt; | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PermModelData\_t](/cs2/dumped_data/schema/modellib/PermModelData_t) | `m_boneFlexDrivers` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [ModelBoneFlexDriver\_t](/deadlock/dumped_data/schema/modellib/ModelBoneFlexDriver_t) | class | differs |


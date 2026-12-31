> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmBoneWeightList"
navbar: dynamic
asidebar: hide
---
# CNmBoneWeightList

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `272 (0x0110)`
- Size bytes: `272`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_skeletonName` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_boneIDs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 224 (0xE0) | - | - | - |
| `m_weights` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 248 (0xF8) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [NmBoneMaskSetDefinition\_t](/cs2/dumped_data/schema/animlib/NmBoneMaskSetDefinition_t) | `m_primaryWeightList` | animlib | - |
| [NmBoneMaskSetDefinition\_t](/cs2/dumped_data/schema/animlib/NmBoneMaskSetDefinition_t) | `m_secondaryWeightLists` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmBoneWeightList](/deadlock/dumped_data/schema/animlib/CNmBoneWeightList) | class | differs |


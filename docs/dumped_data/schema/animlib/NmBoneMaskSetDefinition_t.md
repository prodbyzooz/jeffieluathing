> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NmBoneMaskSetDefinition_t"
navbar: dynamic
asidebar: hide
---
# NmBoneMaskSetDefinition\_t

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `296 (0x0128)`
- Size bytes: `296`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_ID` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_primaryWeightList` | [CNmBoneWeightList](/cs2/dumped_data/schema/animlib/CNmBoneWeightList) | 8 (0x08) | - | - | - |
| `m_secondaryWeightLists` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CNmBoneWeightList](/cs2/dumped_data/schema/animlib/CNmBoneWeightList)&gt; | 280 (0x0118) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmSkeleton](/cs2/dumped_data/schema/animlib/CNmSkeleton) | `m_maskDefinitions` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [NmBoneMaskSetDefinition\_t](/deadlock/dumped_data/schema/animlib/NmBoneMaskSetDefinition_t) | class | differs |


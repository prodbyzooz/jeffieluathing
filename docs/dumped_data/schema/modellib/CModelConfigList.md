> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CModelConfigList"
navbar: dynamic
asidebar: hide
---
# CModelConfigList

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
| `m_bHideMaterialGroupInTools` | [boolean](/cs2/api_reference/lua/base#boolean) | 0 (0x00) | - | - | - |
| `m_bHideRenderColorInTools` | [boolean](/cs2/api_reference/lua/base#boolean) | 1 (0x01) | - | - | - |
| `m_Configs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CModelConfig](/cs2/dumped_data/schema/modellib/CModelConfig)&gt; | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PermModelData\_t](/cs2/dumped_data/schema/modellib/PermModelData_t) | `m_pModelConfigList` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CModelConfigList](/deadlock/dumped_data/schema/modellib/CModelConfigList) | class | differs |


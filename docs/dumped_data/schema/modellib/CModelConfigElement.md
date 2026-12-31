> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CModelConfigElement"
navbar: dynamic
asidebar: hide
---
# CModelConfigElement

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_ElementName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_NestedElements` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CModelConfigElement](/cs2/dumped_data/schema/modellib/CModelConfigElement)&gt; | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CModelConfig](/cs2/dumped_data/schema/modellib/CModelConfig) | `m_Elements` | modellib | - |
| [CModelConfigElement\_AttachedModel](/cs2/dumped_data/schema/modellib/CModelConfigElement_AttachedModel) | - | modellib | class |
| [CModelConfigElement\_Command](/cs2/dumped_data/schema/modellib/CModelConfigElement_Command) | - | modellib | class |
| [CModelConfigElement\_RandomColor](/cs2/dumped_data/schema/modellib/CModelConfigElement_RandomColor) | - | modellib | class |
| [CModelConfigElement\_RandomPick](/cs2/dumped_data/schema/modellib/CModelConfigElement_RandomPick) | - | modellib | class |
| [CModelConfigElement\_SetBodygroup](/cs2/dumped_data/schema/modellib/CModelConfigElement_SetBodygroup) | - | modellib | class |
| [CModelConfigElement\_SetBodygroupOnAttachedModels](/cs2/dumped_data/schema/modellib/CModelConfigElement_SetBodygroupOnAttachedModels) | - | modellib | class |
| [CModelConfigElement\_SetMaterialGroup](/cs2/dumped_data/schema/modellib/CModelConfigElement_SetMaterialGroup) | - | modellib | class |
| [CModelConfigElement\_SetMaterialGroupOnAttachedModels](/cs2/dumped_data/schema/modellib/CModelConfigElement_SetMaterialGroupOnAttachedModels) | - | modellib | class |
| [CModelConfigElement\_SetRenderColor](/cs2/dumped_data/schema/modellib/CModelConfigElement_SetRenderColor) | - | modellib | class |
| [CModelConfigElement\_UserPick](/cs2/dumped_data/schema/modellib/CModelConfigElement_UserPick) | - | modellib | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CModelConfigElement](/deadlock/dumped_data/schema/modellib/CModelConfigElement) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CModelConfigElement_SetBodygroupOnAttachedModels"
navbar: dynamic
asidebar: hide
---
# CModelConfigElement\_SetBodygroupOnAttachedModels

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `88 (0x58)`
- Size bytes: `88`
- Parent: `CModelConfigElement`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CModelConfigElement](/cs2/dumped_data/schema/modellib/CModelConfigElement) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_GroupName` | [string](/cs2/api_reference/lua/base#string) | 72 (0x48) | - | - | - |
| `m_nChoice` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |

## Inherited Fields From CModelConfigElement

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_ElementName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_NestedElements` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CModelConfigElement](/cs2/dumped_data/schema/modellib/CModelConfigElement)&gt; | 16 (0x10) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CModelConfigElement\_SetBodygroupOnAttachedModels](/deadlock/dumped_data/schema/modellib/CModelConfigElement_SetBodygroupOnAttachedModels) | class | differs |


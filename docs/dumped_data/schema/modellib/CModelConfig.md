> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CModelConfig"
navbar: dynamic
asidebar: hide
---
# CModelConfig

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
| `m_ConfigName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_Elements` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CModelConfigElement](/cs2/dumped_data/schema/modellib/CModelConfigElement)&gt; | 8 (0x08) | - | - | - |
| `m_bTopLevel` | [boolean](/cs2/api_reference/lua/base#boolean) | 32 (0x20) | - | - | - |
| `m_bActiveInEditorByDefault` | [boolean](/cs2/api_reference/lua/base#boolean) | 33 (0x21) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CModelConfigList](/cs2/dumped_data/schema/modellib/CModelConfigList) | `m_Configs` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CModelConfig](/deadlock/dumped_data/schema/modellib/CModelConfig) | class | differs |


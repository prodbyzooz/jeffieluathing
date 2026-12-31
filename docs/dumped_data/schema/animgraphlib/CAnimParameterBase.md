> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimParameterBase"
navbar: dynamic
asidebar: hide
---
# CAnimParameterBase

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `112 (0x70)`
- Size bytes: `112`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Name"<br />`MPropertySortPriority`: 100 |
| `m_sComment` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | `MPropertyFriendlyName`: "Comment"<br />`MPropertyAttributeEditor`: "TextBlock()"<br />`MPropertySortPriority`: -100 |
| `m_group` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | `MPropertyReadOnly`<br />`MPropertySortPriority`: -90 |
| `m_id` | [AnimParamID](/cs2/dumped_data/schema/modellib/AnimParamID) | 48 (0x30) | - | - | `MPropertyReadOnly`<br />`MPropertySortPriority`: -90 |
| `m_componentName` | [string](/cs2/api_reference/lua/base#string) | 72 (0x48) | - | - | `MPropertySuppressField`<br />`MPropertyAutoRebuildOnChange` |
| `m_bNetworkingRequested` | [boolean](/cs2/api_reference/lua/base#boolean) | 104 (0x68) | - | - | `MPropertySuppressField` |
| `m_bIsReferenced` | [boolean](/cs2/api_reference/lua/base#boolean) | 105 (0x69) | - | - | `MPropertySuppressField` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CConcreteAnimParameter](/cs2/dumped_data/schema/animgraphlib/CConcreteAnimParameter) | - | animgraphlib | class |
| [CVirtualAnimParameter](/cs2/dumped_data/schema/animgraphlib/CVirtualAnimParameter) | - | animgraphlib | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CAnimParameterBase](/deadlock/dumped_data/schema/animgraphlib/CAnimParameterBase) | class | differs |


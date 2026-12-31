> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CConcreteAnimParameter"
navbar: dynamic
asidebar: hide
---
# CConcreteAnimParameter

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `128 (0x80)`
- Size bytes: `128`
- Parent: `CAnimParameterBase`
- Inherited fields: `7`
- Product: Counter-Strike 2

## Inheritance

- [CAnimParameterBase](/cs2/dumped_data/schema/animgraphlib/CAnimParameterBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_previewButton` | [AnimParamButton\_t](/cs2/dumped_data/schema/animgraphlib/AnimParamButton_t) | 112 (0x70) | - | - | `MPropertyFriendlyName`: "Preview Button" |
| `m_eNetworkSetting` | [AnimParamNetworkSetting](/cs2/dumped_data/schema/animgraphlib/AnimParamNetworkSetting) | 116 (0x74) | - | - | `MPropertyFriendlyName`: "Network" |
| `m_bUseMostRecentValue` | [boolean](/cs2/api_reference/lua/base#boolean) | 120 (0x78) | - | - | `MPropertyFriendlyName`: "Force Latest Value" |
| `m_bAutoReset` | [boolean](/cs2/api_reference/lua/base#boolean) | 121 (0x79) | - | - | `MPropertyFriendlyName`: "Auto Reset" |
| `m_bGameWritable` | [boolean](/cs2/api_reference/lua/base#boolean) | 122 (0x7A) | - | - | `MPropertyFriendlyName`: "Game Writable"<br />`MPropertyGroupName`: "+Permissions"<br />`MPropertyAttrStateCallback` |
| `m_bGraphWritable` | [boolean](/cs2/api_reference/lua/base#boolean) | 123 (0x7B) | - | - | `MPropertyFriendlyName`: "Graph Writable"<br />`MPropertyGroupName`: "+Permissions"<br />`MPropertyAttrStateCallback` |

## Inherited Fields From CAnimParameterBase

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
| [CBoolAnimParameter](/cs2/dumped_data/schema/animgraphlib/CBoolAnimParameter) | - | animgraphlib | class |
| [CEnumAnimParameter](/cs2/dumped_data/schema/animgraphlib/CEnumAnimParameter) | - | animgraphlib | class |
| [CFloatAnimParameter](/cs2/dumped_data/schema/animgraphlib/CFloatAnimParameter) | - | animgraphlib | class |
| [CIntAnimParameter](/cs2/dumped_data/schema/animgraphlib/CIntAnimParameter) | - | animgraphlib | class |
| [CQuaternionAnimParameter](/cs2/dumped_data/schema/animgraphlib/CQuaternionAnimParameter) | - | animgraphlib | class |
| [CSymbolAnimParameter](/cs2/dumped_data/schema/animgraphlib/CSymbolAnimParameter) | - | animgraphlib | class |
| [CVectorAnimParameter](/cs2/dumped_data/schema/animgraphlib/CVectorAnimParameter) | - | animgraphlib | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CConcreteAnimParameter](/deadlock/dumped_data/schema/animgraphlib/CConcreteAnimParameter) | class | differs |


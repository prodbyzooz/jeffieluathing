> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CEnumAnimParameter"
navbar: dynamic
asidebar: hide
---
# CEnumAnimParameter

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `216 (0xD8)`
- Size bytes: `216`
- Parent: `CConcreteAnimParameter`
- Inherited fields: `13`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Enum Parameter"

## Inheritance

- [CConcreteAnimParameter](/cs2/dumped_data/schema/animgraphlib/CConcreteAnimParameter) (class)
- [CAnimParameterBase](/cs2/dumped_data/schema/animgraphlib/CAnimParameterBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_defaultValue` | [number](/cs2/api_reference/lua/base#number) | 136 (0x88) | - | - | `MPropertyFriendlyName`: "Default Value" |
| `m_enumOptions` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 144 (0x90) | - | - | `MPropertyFriendlyName`: "Values" |
| `m_vecEnumReferenced` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[integer](/cs2/api_reference/lua/base#integer)&gt; | 168 (0xA8) | - | - | `MPropertySuppressField` |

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

## Inherited Fields From CConcreteAnimParameter

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_previewButton` | [AnimParamButton\_t](/cs2/dumped_data/schema/animgraphlib/AnimParamButton_t) | 112 (0x70) | - | - | `MPropertyFriendlyName`: "Preview Button" |
| `m_eNetworkSetting` | [AnimParamNetworkSetting](/cs2/dumped_data/schema/animgraphlib/AnimParamNetworkSetting) | 116 (0x74) | - | - | `MPropertyFriendlyName`: "Network" |
| `m_bUseMostRecentValue` | [boolean](/cs2/api_reference/lua/base#boolean) | 120 (0x78) | - | - | `MPropertyFriendlyName`: "Force Latest Value" |
| `m_bAutoReset` | [boolean](/cs2/api_reference/lua/base#boolean) | 121 (0x79) | - | - | `MPropertyFriendlyName`: "Auto Reset" |
| `m_bGameWritable` | [boolean](/cs2/api_reference/lua/base#boolean) | 122 (0x7A) | - | - | `MPropertyFriendlyName`: "Game Writable"<br />`MPropertyGroupName`: "+Permissions"<br />`MPropertyAttrStateCallback` |
| `m_bGraphWritable` | [boolean](/cs2/api_reference/lua/base#boolean) | 123 (0x7B) | - | - | `MPropertyFriendlyName`: "Graph Writable"<br />`MPropertyGroupName`: "+Permissions"<br />`MPropertyAttrStateCallback` |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CEnumAnimParameter](/deadlock/dumped_data/schema/animgraphlib/CEnumAnimParameter) | class | differs |


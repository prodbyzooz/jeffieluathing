> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CClothSettingsAnimTag"
navbar: dynamic
asidebar: hide
---
# CClothSettingsAnimTag

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `112 (0x70)`
- Size bytes: `112`
- Parent: `CAnimTagBase`
- Inherited fields: `5`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Cloth Settings Tag"

## Inheritance

- [CAnimTagBase](/cs2/dumped_data/schema/animgraphlib/CAnimTagBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flStiffness` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | `MPropertyFriendlyName`: "Stiffness"<br />`MPropertyAttributeRange`: "0 1" |
| `m_flEaseIn` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | `MPropertyFriendlyName`: "EaseIn"<br />`MPropertyAttributeRange`: "0 1" |
| `m_flEaseOut` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | `MPropertyFriendlyName`: "EaseOut"<br />`MPropertyAttributeRange`: "0 1" |
| `m_nVertexSet` | [string](/cs2/api_reference/lua/base#string) | 104 (0x68) | - | - | `MPropertyFriendlyName`: "VertexSet" |

## Inherited Fields From CAnimTagBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Name"<br />`MPropertySortPriority`: 100 |
| `m_sComment` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | `MPropertyFriendlyName`: "Comment"<br />`MPropertyAttributeEditor`: "TextBlock()"<br />`MPropertySortPriority`: -100 |
| `m_group` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | `MPropertySuppressField` |
| `m_tagID` | [AnimTagID](/cs2/dumped_data/schema/modellib/AnimTagID) | 48 (0x30) | - | - | `MPropertySuppressField` |
| `m_bIsReferenced` | [boolean](/cs2/api_reference/lua/base#boolean) | 72 (0x48) | - | - | `MPropertySuppressField` |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CClothSettingsAnimTag](/deadlock/dumped_data/schema/animgraphlib/CClothSettingsAnimTag) | class | differs |


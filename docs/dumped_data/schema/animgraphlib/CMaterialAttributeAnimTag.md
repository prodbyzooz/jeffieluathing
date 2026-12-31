> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMaterialAttributeAnimTag"
navbar: dynamic
asidebar: hide
---
# CMaterialAttributeAnimTag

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

- `MPropertyFriendlyName`: "Material Attribute Tag"

## Inheritance

- [CAnimTagBase](/cs2/dumped_data/schema/animgraphlib/CAnimTagBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_AttributeName` | [string](/cs2/api_reference/lua/base#string) | 88 (0x58) | - | - | `MPropertyFriendlyName`: "Attribute Name" |
| `m_AttributeType` | [MatterialAttributeTagType\_t](/cs2/dumped_data/schema/animgraphlib/MatterialAttributeTagType_t) | 96 (0x60) | - | - | `MPropertyFriendlyName`: "Attribute Type"<br />`MPropertyAutoRebuildOnChange` |
| `m_flValue` | [number](/cs2/api_reference/lua/base#number) | 100 (0x64) | - | - | `MPropertyFriendlyName`: "Value"<br />`MPropertyAttrStateCallback` |
| `m_Color` | [Color](/cs2/api_reference/mathlib/color#color-1) | 104 (0x68) | - | - | `MPropertyFriendlyName`: "Color"<br />`MPropertyAttrStateCallback` |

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
| Deadlock | animgraphlib | [CMaterialAttributeAnimTag](/deadlock/dumped_data/schema/animgraphlib/CMaterialAttributeAnimTag) | class | differs |


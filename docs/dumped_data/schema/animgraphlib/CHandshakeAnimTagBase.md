> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CHandshakeAnimTagBase"
navbar: dynamic
asidebar: hide
---
# CHandshakeAnimTagBase

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `88 (0x58)`
- Size bytes: `88`
- Parent: `CAnimTagBase`
- Inherited fields: `5`
- Product: Counter-Strike 2

## Inheritance

- [CAnimTagBase](/cs2/dumped_data/schema/animgraphlib/CAnimTagBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bIsDisableTag` | [boolean](/cs2/api_reference/lua/base#boolean) | 80 (0x50) | - | - | `MPropertyFriendlyName`: "Disables Handshake" |

## Inherited Fields From CAnimTagBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Name"<br />`MPropertySortPriority`: 100 |
| `m_sComment` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | `MPropertyFriendlyName`: "Comment"<br />`MPropertyAttributeEditor`: "TextBlock()"<br />`MPropertySortPriority`: -100 |
| `m_group` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | `MPropertySuppressField` |
| `m_tagID` | [AnimTagID](/cs2/dumped_data/schema/modellib/AnimTagID) | 48 (0x30) | - | - | `MPropertySuppressField` |
| `m_bIsReferenced` | [boolean](/cs2/api_reference/lua/base#boolean) | 72 (0x48) | - | - | `MPropertySuppressField` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMovementHandshakeAnimTag](/cs2/dumped_data/schema/animgraphlib/CMovementHandshakeAnimTag) | - | animgraphlib | class |
| [CTaskHandshakeAnimTag](/cs2/dumped_data/schema/animgraphlib/CTaskHandshakeAnimTag) | - | animgraphlib | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CHandshakeAnimTagBase](/deadlock/dumped_data/schema/animgraphlib/CHandshakeAnimTagBase) | class | differs |


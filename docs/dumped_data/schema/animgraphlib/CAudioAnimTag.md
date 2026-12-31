> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAudioAnimTag"
navbar: dynamic
asidebar: hide
---
# CAudioAnimTag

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

- `MPropertyFriendlyName`: "Audio Tag"

## Inheritance

- [CAnimTagBase](/cs2/dumped_data/schema/animgraphlib/CAnimTagBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_clipName` | [string](/cs2/api_reference/lua/base#string) | 88 (0x58) | - | - | `MPropertyFriendlyName`: "Sound Event"<br />`MPropertyAttributeEditor`: "SoundPicker()" |
| `m_attachmentName` | [string](/cs2/api_reference/lua/base#string) | 96 (0x60) | - | - | `MPropertyFriendlyName`: "Attachment"<br />`MPropertyAttributeChoiceName`: "Attachment" |
| `m_flVolume` | [number](/cs2/api_reference/lua/base#number) | 104 (0x68) | - | - | `MPropertyFriendlyName`: "Volume"<br />`MPropertyAttributeRange`: "0 1" |
| `m_bStopWhenTagEnds` | [boolean](/cs2/api_reference/lua/base#boolean) | 108 (0x6C) | - | - | `MPropertyFriendlyName`: "Stop on Tag End" |
| `m_bStopWhenGraphEnds` | [boolean](/cs2/api_reference/lua/base#boolean) | 109 (0x6D) | - | - | `MPropertyFriendlyName`: "Stop When Graph Destroyed" |
| `m_bPlayOnServer` | [boolean](/cs2/api_reference/lua/base#boolean) | 110 (0x6E) | - | - | `MPropertyFriendlyName`: "Play on Server" |
| `m_bPlayOnClient` | [boolean](/cs2/api_reference/lua/base#boolean) | 111 (0x6F) | - | - | `MPropertyFriendlyName`: "Play on Client" |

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
| Deadlock | animgraphlib | [CAudioAnimTag](/deadlock/dumped_data/schema/animgraphlib/CAudioAnimTag) | class | differs |


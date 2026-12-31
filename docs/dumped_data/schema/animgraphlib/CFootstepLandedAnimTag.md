> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CFootstepLandedAnimTag"
navbar: dynamic
asidebar: hide
---
# CFootstepLandedAnimTag

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `128 (0x80)`
- Size bytes: `128`
- Parent: `CAnimTagBase`
- Inherited fields: `5`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "FootstepLanded Tag"

## Inheritance

- [CAnimTagBase](/cs2/dumped_data/schema/animgraphlib/CAnimTagBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_FootstepType` | [FootstepLandedFootSoundType\_t](/cs2/dumped_data/schema/animgraphlib/FootstepLandedFootSoundType_t) | 88 (0x58) | - | - | `MPropertyFriendlyName`: "Footstep Type" |
| `m_OverrideSoundName` | [string](/cs2/api_reference/lua/base#string) | 96 (0x60) | - | - | `MPropertyFriendlyName`: "Override Sound"<br />`MPropertyAttributeChoiceName`: "Sound" |
| `m_DebugAnimSourceString` | [string](/cs2/api_reference/lua/base#string) | 104 (0x68) | - | - | `MPropertyFriendlyName`: "Debug Name" |
| `m_BoneName` | [string](/cs2/api_reference/lua/base#string) | 112 (0x70) | - | - | `MPropertyFriendlyName`: "Bone Name"<br />`MPropertyAttributeChoiceName`: "Bone" |
| `m_footstepJumpPhase` | [FootstepJumpPhase\_t](/cs2/dumped_data/schema/animgraphlib/FootstepJumpPhase_t) | 120 (0x78) | - | - | `MPropertyFriendlyName`: "Jump Phase" |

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
| Deadlock | animgraphlib | [CFootstepLandedAnimTag](/deadlock/dumped_data/schema/animgraphlib/CFootstepLandedAnimTag) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CParticleAnimTag"
navbar: dynamic
asidebar: hide
---
# CParticleAnimTag

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `152 (0x98)`
- Size bytes: `152`
- Parent: `CAnimTagBase`
- Inherited fields: `5`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Particle Tag"

## Inheritance

- [CAnimTagBase](/cs2/dumped_data/schema/animgraphlib/CAnimTagBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hParticleSystem` | [value.View](/cs2/api_reference/engine/value#valueview) | 88 (0x58) | - | - | `MPropertySuppressField` |
| `m_particleSystemName` | [string](/cs2/api_reference/lua/base#string) | 96 (0x60) | - | - | `MPropertyAttributeEditor`: "AssetBrowse( vpcf )"<br />`MPropertyFriendlyName`: "Particle System" |
| `m_configName` | [string](/cs2/api_reference/lua/base#string) | 104 (0x68) | - | - | `MPropertyFriendlyName`: "Configuration" |
| `m_bDetachFromOwner` | [boolean](/cs2/api_reference/lua/base#boolean) | 112 (0x70) | - | - | `MPropertyFriendlyName`: "Detach From Owner" |
| `m_bAggregate` | [boolean](/cs2/api_reference/lua/base#boolean) | 113 (0x71) | - | - | `MPropertyFriendlyName`: "Attempt to Aggregate" |
| `m_bStopWhenTagEnds` | [boolean](/cs2/api_reference/lua/base#boolean) | 114 (0x72) | - | - | `MPropertyFriendlyName`: "Stop on Tag End"<br />`MPropertyGroupName`: "Ending" |
| `m_bTagEndStopIsInstant` | [boolean](/cs2/api_reference/lua/base#boolean) | 115 (0x73) | - | - | `MPropertyFriendlyName`: "Tag End Stop is Instant"<br />`MPropertyGroupName`: "Ending" |
| `m_attachmentName` | [string](/cs2/api_reference/lua/base#string) | 120 (0x78) | - | - | `MPropertyFriendlyName`: "Attachment"<br />`MPropertyGroupName`: "Attachments"<br />`MPropertyAttributeChoiceName`: "Attachment" |
| `m_attachmentType` | [ParticleAttachment\_t](/cs2/dumped_data/schema/animationsystem/ParticleAttachment_t) | 128 (0x80) | - | - | `MPropertyFriendlyName`: "Attachment Type"<br />`MPropertyGroupName`: "Attachments" |
| `m_attachmentCP1Name` | [string](/cs2/api_reference/lua/base#string) | 136 (0x88) | - | - | `MPropertyFriendlyName`: "Attachment (Control Point 1)"<br />`MPropertyGroupName`: "Attachments"<br />`MPropertyAttributeChoiceName`: "Attachment" |
| `m_attachmentCP1Type` | [ParticleAttachment\_t](/cs2/dumped_data/schema/animationsystem/ParticleAttachment_t) | 144 (0x90) | - | - | `MPropertyFriendlyName`: "Attachment Type (Control Point 1)"<br />`MPropertyGroupName`: "Attachments" |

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
| Deadlock | animgraphlib | [CParticleAnimTag](/deadlock/dumped_data/schema/animgraphlib/CParticleAnimTag) | class | differs |


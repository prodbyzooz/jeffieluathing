> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimTagBase"
navbar: dynamic
asidebar: hide
---
# CAnimTagBase

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `80 (0x50)`
- Size bytes: `80`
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
| `m_group` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | `MPropertySuppressField` |
| `m_tagID` | [AnimTagID](/cs2/dumped_data/schema/modellib/AnimTagID) | 48 (0x30) | - | - | `MPropertySuppressField` |
| `m_bIsReferenced` | [boolean](/cs2/api_reference/lua/base#boolean) | 72 (0x48) | - | - | `MPropertySuppressField` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAudioAnimTag](/cs2/dumped_data/schema/animgraphlib/CAudioAnimTag) | - | animgraphlib | class |
| [CBodyGroupAnimTag](/cs2/dumped_data/schema/animgraphlib/CBodyGroupAnimTag) | - | animgraphlib | class |
| [CClothSettingsAnimTag](/cs2/dumped_data/schema/animgraphlib/CClothSettingsAnimTag) | - | animgraphlib | class |
| [CFootFallAnimTag](/cs2/dumped_data/schema/animgraphlib/CFootFallAnimTag) | - | animgraphlib | class |
| [CFootstepLandedAnimTag](/cs2/dumped_data/schema/animgraphlib/CFootstepLandedAnimTag) | - | animgraphlib | class |
| [CHandshakeAnimTagBase](/cs2/dumped_data/schema/animgraphlib/CHandshakeAnimTagBase) | - | animgraphlib | class |
| [CMaterialAttributeAnimTag](/cs2/dumped_data/schema/animgraphlib/CMaterialAttributeAnimTag) | - | animgraphlib | class |
| [CParticleAnimTag](/cs2/dumped_data/schema/animgraphlib/CParticleAnimTag) | - | animgraphlib | class |
| [CRagdollAnimTag](/cs2/dumped_data/schema/animgraphlib/CRagdollAnimTag) | - | animgraphlib | class |
| [CSequenceFinishedAnimTag](/cs2/dumped_data/schema/animgraphlib/CSequenceFinishedAnimTag) | - | animgraphlib | class |
| [CStringAnimTag](/cs2/dumped_data/schema/animgraphlib/CStringAnimTag) | - | animgraphlib | class |
| [CTaskStatusAnimTag](/cs2/dumped_data/schema/animgraphlib/CTaskStatusAnimTag) | - | animgraphlib | class |
| [CWarpSectionAnimTagBase](/cs2/dumped_data/schema/animgraphlib/CWarpSectionAnimTagBase) | - | animgraphlib | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CAnimTagBase](/deadlock/dumped_data/schema/animgraphlib/CAnimTagBase) | class | differs |


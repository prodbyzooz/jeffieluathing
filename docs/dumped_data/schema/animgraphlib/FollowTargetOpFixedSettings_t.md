> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FollowTargetOpFixedSettings_t"
navbar: dynamic
asidebar: hide
---
# FollowTargetOpFixedSettings\_t

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_boneIndex` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_bBoneTarget` | [boolean](/cs2/api_reference/lua/base#boolean) | 4 (0x04) | - | - | - |
| `m_boneTargetIndex` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_bWorldCoodinateTarget` | [boolean](/cs2/api_reference/lua/base#boolean) | 12 (0x0C) | - | - | - |
| `m_bMatchTargetOrientation` | [boolean](/cs2/api_reference/lua/base#boolean) | 13 (0x0D) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFollowTargetUpdateNode](/cs2/dumped_data/schema/animgraphlib/CFollowTargetUpdateNode) | `m_opFixedData` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [FollowTargetOpFixedSettings\_t](/deadlock/dumped_data/schema/animgraphlib/FollowTargetOpFixedSettings_t) | class | differs |


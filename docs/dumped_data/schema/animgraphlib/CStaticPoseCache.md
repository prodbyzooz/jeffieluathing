> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CStaticPoseCache"
navbar: dynamic
asidebar: hide
---
# CStaticPoseCache

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_poses` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CCachedPose](/cs2/dumped_data/schema/animgraphlib/CCachedPose)&gt; | 16 (0x10) | - | - | - |
| `m_nBoneCount` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_nMorphCount` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CStaticPoseCacheBuilder](/cs2/dumped_data/schema/animgraphlib/CStaticPoseCacheBuilder) | - | animgraphlib | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CStaticPoseCache](/deadlock/dumped_data/schema/animgraphlib/CStaticPoseCache) | class | differs |


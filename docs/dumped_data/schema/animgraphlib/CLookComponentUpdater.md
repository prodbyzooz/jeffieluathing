> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CLookComponentUpdater"
navbar: dynamic
asidebar: hide
---
# CLookComponentUpdater

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `CAnimComponentUpdater`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [CAnimComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CAnimComponentUpdater) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hLookHeading` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 52 (0x34) | - | - | - |
| `m_hLookHeadingNormalized` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 54 (0x36) | - | - | - |
| `m_hLookHeadingVelocity` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 56 (0x38) | - | - | - |
| `m_hLookPitch` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 58 (0x3A) | - | - | - |
| `m_hLookDistance` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 60 (0x3C) | - | - | - |
| `m_hLookDirection` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 62 (0x3E) | - | - | - |
| `m_hLookTarget` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 64 (0x40) | - | - | - |
| `m_hLookTargetWorldSpace` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 66 (0x42) | - | - | - |
| `m_bNetworkLookTarget` | [boolean](/cs2/api_reference/lua/base#boolean) | 68 (0x44) | - | - | - |

## Inherited Fields From CAnimComponentUpdater

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `m_id` | [AnimComponentID](/cs2/dumped_data/schema/modellib/AnimComponentID) | 32 (0x20) | - | - | - |
| `m_networkMode` | [AnimNodeNetworkMode](/cs2/dumped_data/schema/animgraphlib/AnimNodeNetworkMode) | 36 (0x24) | - | - | - |
| `m_bStartEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 40 (0x28) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CLookComponentUpdater](/deadlock/dumped_data/schema/animgraphlib/CLookComponentUpdater) | class | differs |


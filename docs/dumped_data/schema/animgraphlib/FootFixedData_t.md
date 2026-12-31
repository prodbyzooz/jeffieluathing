> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FootFixedData_t"
navbar: dynamic
asidebar: hide
---
# FootFixedData\_t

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
| `m_vToeOffset` | [VectorAligned](/cs2/api_reference/mathlib/vectoraligned#vectoraligned) | 0 (0x00) | - | - | - |
| `m_vHeelOffset` | [VectorAligned](/cs2/api_reference/mathlib/vectoraligned#vectoraligned) | 16 (0x10) | - | - | - |
| `m_nTargetBoneIndex` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_nAnkleBoneIndex` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_nIKAnchorBoneIndex` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_ikChainIndex` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_flMaxIKLength` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_nFootIndex` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_nTagIndex` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_flMaxRotationLeft` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |
| `m_flMaxRotationRight` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [FootLockPoseOpFixedSettings](/cs2/dumped_data/schema/animgraphlib/FootLockPoseOpFixedSettings) | `m_footInfo` | animgraphlib | - |
| [FootPinningPoseOpFixedData\_t](/cs2/dumped_data/schema/animgraphlib/FootPinningPoseOpFixedData_t) | `m_footInfo` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [FootFixedData\_t](/deadlock/dumped_data/schema/animgraphlib/FootFixedData_t) | class | differs |


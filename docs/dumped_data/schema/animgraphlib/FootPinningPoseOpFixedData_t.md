> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FootPinningPoseOpFixedData_t"
navbar: dynamic
asidebar: hide
---
# FootPinningPoseOpFixedData\_t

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
| `m_footInfo` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FootFixedData\_t](/cs2/dumped_data/schema/animgraphlib/FootFixedData_t)&gt; | 0 (0x00) | - | - | - |
| `m_flBlendTime` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_flLockBreakDistance` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_flMaxLegTwist` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_nHipBoneIndex` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_bApplyLegTwistLimits` | [boolean](/cs2/api_reference/lua/base#boolean) | 40 (0x28) | - | - | - |
| `m_bApplyFootRotationLimits` | [boolean](/cs2/api_reference/lua/base#boolean) | 41 (0x29) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFootPinningUpdateNode](/cs2/dumped_data/schema/animgraphlib/CFootPinningUpdateNode) | `m_poseOpFixedData` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [FootPinningPoseOpFixedData\_t](/deadlock/dumped_data/schema/animgraphlib/FootPinningPoseOpFixedData_t) | class | differs |


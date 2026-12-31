> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimAttachment"
navbar: dynamic
asidebar: hide
---
# CAnimAttachment

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `128 (0x80)`
- Size bytes: `128`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_influenceRotations` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[Quaternion](/cs2/api_reference/mathlib/quaternion#quaternion-1), 3&gt; | 0 (0x00) | - | - | - |
| `m_influenceOffsets` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[VectorAligned](/cs2/api_reference/mathlib/vectoraligned#vectoraligned), 3&gt; | 48 (0x30) | - | - | - |
| `m_influenceIndices` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 3&gt; | 96 (0x60) | - | - | - |
| `m_influenceWeights` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 3&gt; | 108 (0x6C) | - | - | - |
| `m_numInfluences` | [number](/cs2/api_reference/lua/base#number) | 120 (0x78) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AimMatrixOpFixedSettings\_t](/cs2/dumped_data/schema/animgraphlib/AimMatrixOpFixedSettings_t) | `m_attachment` | animgraphlib | - |
| [FollowAttachmentSettings\_t](/cs2/dumped_data/schema/animgraphlib/FollowAttachmentSettings_t) | `m_attachment` | animgraphlib | - |
| [LookAtOpFixedSettings\_t](/cs2/dumped_data/schema/animgraphlib/LookAtOpFixedSettings_t) | `m_attachment` | animgraphlib | - |
| [TwoBoneIKSettings\_t](/cs2/dumped_data/schema/animgraphlib/TwoBoneIKSettings_t) | `m_endEffectorAttachment` | animgraphlib | - |
| [TwoBoneIKSettings\_t](/cs2/dumped_data/schema/animgraphlib/TwoBoneIKSettings_t) | `m_targetAttachment` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CAnimAttachment](/deadlock/dumped_data/schema/modellib/CAnimAttachment) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "TwoBoneIKSettings_t"
navbar: dynamic
asidebar: hide
---
# TwoBoneIKSettings\_t

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `352 (0x0160)`
- Size bytes: `352`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_endEffectorType` | [IkEndEffectorType](/cs2/dumped_data/schema/animgraphlib/IkEndEffectorType) | 0 (0x00) | - | - | - |
| `m_endEffectorAttachment` | [CAnimAttachment](/cs2/dumped_data/schema/modellib/CAnimAttachment) | 16 (0x10) | - | - | - |
| `m_targetType` | [IkTargetType](/cs2/dumped_data/schema/animgraphlib/IkTargetType) | 144 (0x90) | - | - | - |
| `m_targetAttachment` | [CAnimAttachment](/cs2/dumped_data/schema/modellib/CAnimAttachment) | 160 (0xA0) | - | - | - |
| `m_targetBoneIndex` | [number](/cs2/api_reference/lua/base#number) | 288 (0x0120) | - | - | - |
| `m_hPositionParam` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 292 (0x0124) | - | - | - |
| `m_hRotationParam` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 294 (0x0126) | - | - | - |
| `m_bAlwaysUseFallbackHinge` | [boolean](/cs2/api_reference/lua/base#boolean) | 296 (0x0128) | - | - | - |
| `m_vLsFallbackHingeAxis` | [VectorAligned](/cs2/api_reference/mathlib/vectoraligned#vectoraligned) | 304 (0x0130) | - | - | - |
| `m_nFixedBoneIndex` | [number](/cs2/api_reference/lua/base#number) | 320 (0x0140) | - | - | - |
| `m_nMiddleBoneIndex` | [number](/cs2/api_reference/lua/base#number) | 324 (0x0144) | - | - | - |
| `m_nEndBoneIndex` | [number](/cs2/api_reference/lua/base#number) | 328 (0x0148) | - | - | - |
| `m_bMatchTargetOrientation` | [boolean](/cs2/api_reference/lua/base#boolean) | 332 (0x014C) | - | - | - |
| `m_bConstrainTwist` | [boolean](/cs2/api_reference/lua/base#boolean) | 333 (0x014D) | - | - | - |
| `m_flMaxTwist` | [number](/cs2/api_reference/lua/base#number) | 336 (0x0150) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CTwoBoneIKUpdateNode](/cs2/dumped_data/schema/animgraphlib/CTwoBoneIKUpdateNode) | `m_opFixedData` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [TwoBoneIKSettings\_t](/deadlock/dumped_data/schema/animgraphlib/TwoBoneIKSettings_t) | class | differs |


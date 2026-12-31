> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FootLockPoseOpFixedSettings"
navbar: dynamic
asidebar: hide
---
# FootLockPoseOpFixedSettings

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `104 (0x68)`
- Size bytes: `104`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_footInfo` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FootFixedData\_t](/cs2/dumped_data/schema/animgraphlib/FootFixedData_t)&gt; | 0 (0x00) | - | - | - |
| `m_hipDampingSettings` | [CAnimInputDamping](/cs2/dumped_data/schema/animgraphlib/CAnimInputDamping) | 24 (0x18) | - | - | - |
| `m_nHipBoneIndex` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_ikSolverType` | [IKSolverType](/cs2/dumped_data/schema/animgraphlib/IKSolverType) | 52 (0x34) | - | - | - |
| `m_bApplyTilt` | [boolean](/cs2/api_reference/lua/base#boolean) | 56 (0x38) | - | - | - |
| `m_bApplyHipDrop` | [boolean](/cs2/api_reference/lua/base#boolean) | 57 (0x39) | - | - | - |
| `m_bAlwaysUseFallbackHinge` | [boolean](/cs2/api_reference/lua/base#boolean) | 58 (0x3A) | - | - | - |
| `m_bApplyFootRotationLimits` | [boolean](/cs2/api_reference/lua/base#boolean) | 59 (0x3B) | - | - | - |
| `m_bApplyLegTwistLimits` | [boolean](/cs2/api_reference/lua/base#boolean) | 60 (0x3C) | - | - | - |
| `m_flMaxFootHeight` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_flExtensionScale` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |
| `m_flMaxLegTwist` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_bEnableLockBreaking` | [boolean](/cs2/api_reference/lua/base#boolean) | 76 (0x4C) | - | - | - |
| `m_flLockBreakTolerance` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_flLockBlendTime` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |
| `m_bEnableStretching` | [boolean](/cs2/api_reference/lua/base#boolean) | 88 (0x58) | - | - | - |
| `m_flMaxStretchAmount` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | - |
| `m_flStretchExtensionScale` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFootLockUpdateNode](/cs2/dumped_data/schema/animgraphlib/CFootLockUpdateNode) | `m_opFixedSettings` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [FootLockPoseOpFixedSettings](/deadlock/dumped_data/schema/animgraphlib/FootLockPoseOpFixedSettings) | class | differs |


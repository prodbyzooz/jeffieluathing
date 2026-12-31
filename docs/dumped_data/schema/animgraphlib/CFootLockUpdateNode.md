> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CFootLockUpdateNode"
navbar: dynamic
asidebar: hide
---
# CFootLockUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `344 (0x0158)`
- Size bytes: `344`
- Parent: `CUnaryUpdateNode`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [CUnaryUpdateNode](/cs2/dumped_data/schema/animgraphlib/CUnaryUpdateNode) (class)
- [CAnimUpdateNodeBase](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_opFixedSettings` | [FootLockPoseOpFixedSettings](/cs2/dumped_data/schema/animgraphlib/FootLockPoseOpFixedSettings) | 112 (0x70) | - | - | - |
| `m_footSettings` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FootFixedSettings](/cs2/dumped_data/schema/animgraphlib/FootFixedSettings)&gt; | 224 (0xE0) | - | - | - |
| `m_hipShiftDamping` | [CAnimInputDamping](/cs2/dumped_data/schema/animgraphlib/CAnimInputDamping) | 248 (0xF8) | - | - | - |
| `m_rootHeightDamping` | [CAnimInputDamping](/cs2/dumped_data/schema/animgraphlib/CAnimInputDamping) | 272 (0x0110) | - | - | - |
| `m_flStrideCurveScale` | [number](/cs2/api_reference/lua/base#number) | 296 (0x0128) | - | - | - |
| `m_flStrideCurveLimitScale` | [number](/cs2/api_reference/lua/base#number) | 300 (0x012C) | - | - | - |
| `m_flStepHeightIncreaseScale` | [number](/cs2/api_reference/lua/base#number) | 304 (0x0130) | - | - | - |
| `m_flStepHeightDecreaseScale` | [number](/cs2/api_reference/lua/base#number) | 308 (0x0134) | - | - | - |
| `m_flHipShiftScale` | [number](/cs2/api_reference/lua/base#number) | 312 (0x0138) | - | - | - |
| `m_flBlendTime` | [number](/cs2/api_reference/lua/base#number) | 316 (0x013C) | - | - | - |
| `m_flMaxRootHeightOffset` | [number](/cs2/api_reference/lua/base#number) | 320 (0x0140) | - | - | - |
| `m_flMinRootHeightOffset` | [number](/cs2/api_reference/lua/base#number) | 324 (0x0144) | - | - | - |
| `m_flTiltPlanePitchSpringStrength` | [number](/cs2/api_reference/lua/base#number) | 328 (0x0148) | - | - | - |
| `m_flTiltPlaneRollSpringStrength` | [number](/cs2/api_reference/lua/base#number) | 332 (0x014C) | - | - | - |
| `m_bApplyFootRotationLimits` | [boolean](/cs2/api_reference/lua/base#boolean) | 336 (0x0150) | - | - | - |
| `m_bApplyHipShift` | [boolean](/cs2/api_reference/lua/base#boolean) | 337 (0x0151) | - | - | - |
| `m_bModulateStepHeight` | [boolean](/cs2/api_reference/lua/base#boolean) | 338 (0x0152) | - | - | - |
| `m_bResetChild` | [boolean](/cs2/api_reference/lua/base#boolean) | 339 (0x0153) | - | - | - |
| `m_bEnableVerticalCurvedPaths` | [boolean](/cs2/api_reference/lua/base#boolean) | 340 (0x0154) | - | - | - |
| `m_bEnableRootHeightDamping` | [boolean](/cs2/api_reference/lua/base#boolean) | 341 (0x0155) | - | - | - |

## Inherited Fields From CAnimUpdateNodeBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nodePath` | [CAnimNodePath](/cs2/dumped_data/schema/animgraphlib/CAnimNodePath) | 24 (0x18) | - | - | - |
| `m_networkMode` | [AnimNodeNetworkMode](/cs2/dumped_data/schema/animgraphlib/AnimNodeNetworkMode) | 72 (0x48) | - | - | - |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | - |

## Inherited Fields From CUnaryUpdateNode

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pChildNode` | [CAnimUpdateNodeRef](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeRef) | 96 (0x60) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CFootLockUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CFootLockUpdateNode) | class | differs |


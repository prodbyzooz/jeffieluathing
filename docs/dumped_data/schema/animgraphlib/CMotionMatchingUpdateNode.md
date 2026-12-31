> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMotionMatchingUpdateNode"
navbar: dynamic
asidebar: hide
---
# CMotionMatchingUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `328 (0x0148)`
- Size bytes: `328`
- Parent: `CLeafUpdateNode`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CLeafUpdateNode](/cs2/dumped_data/schema/animgraphlib/CLeafUpdateNode) (class)
- [CAnimUpdateNodeBase](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_dataSet` | [CMotionDataSet](/cs2/dumped_data/schema/animgraphlib/CMotionDataSet) | 88 (0x58) | - | - | - |
| `m_metrics` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 120 (0x78) | - | - | - |
| `m_weights` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 144 (0x90) | - | - | - |
| `m_bSearchEveryTick` | [boolean](/cs2/api_reference/lua/base#boolean) | 224 (0xE0) | - | - | - |
| `m_flSearchInterval` | [number](/cs2/api_reference/lua/base#number) | 228 (0xE4) | - | - | - |
| `m_bSearchWhenClipEnds` | [boolean](/cs2/api_reference/lua/base#boolean) | 232 (0xE8) | - | - | - |
| `m_bSearchWhenGoalChanges` | [boolean](/cs2/api_reference/lua/base#boolean) | 233 (0xE9) | - | - | - |
| `m_blendCurve` | [CBlendCurve](/cs2/dumped_data/schema/animgraphlib/CBlendCurve) | 236 (0xEC) | - | - | - |
| `m_flSampleRate` | [number](/cs2/api_reference/lua/base#number) | 244 (0xF4) | - | - | - |
| `m_flBlendTime` | [number](/cs2/api_reference/lua/base#number) | 248 (0xF8) | - | - | - |
| `m_bLockClipWhenWaning` | [boolean](/cs2/api_reference/lua/base#boolean) | 252 (0xFC) | - | - | - |
| `m_flSelectionThreshold` | [number](/cs2/api_reference/lua/base#number) | 256 (0x0100) | - | - | - |
| `m_flReselectionTimeWindow` | [number](/cs2/api_reference/lua/base#number) | 260 (0x0104) | - | - | - |
| `m_bEnableRotationCorrection` | [boolean](/cs2/api_reference/lua/base#boolean) | 264 (0x0108) | - | - | - |
| `m_bGoalAssist` | [boolean](/cs2/api_reference/lua/base#boolean) | 265 (0x0109) | - | - | - |
| `m_flGoalAssistDistance` | [number](/cs2/api_reference/lua/base#number) | 268 (0x010C) | - | - | - |
| `m_flGoalAssistTolerance` | [number](/cs2/api_reference/lua/base#number) | 272 (0x0110) | - | - | - |
| `m_distanceScale_Damping` | [CAnimInputDamping](/cs2/dumped_data/schema/animgraphlib/CAnimInputDamping) | 280 (0x0118) | - | - | - |
| `m_flDistanceScale_OuterRadius` | [number](/cs2/api_reference/lua/base#number) | 304 (0x0130) | - | - | - |
| `m_flDistanceScale_InnerRadius` | [number](/cs2/api_reference/lua/base#number) | 308 (0x0134) | - | - | - |
| `m_flDistanceScale_MaxScale` | [number](/cs2/api_reference/lua/base#number) | 312 (0x0138) | - | - | - |
| `m_flDistanceScale_MinScale` | [number](/cs2/api_reference/lua/base#number) | 316 (0x013C) | - | - | - |
| `m_bEnableDistanceScaling` | [boolean](/cs2/api_reference/lua/base#boolean) | 320 (0x0140) | - | - | - |

## Inherited Fields From CAnimUpdateNodeBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nodePath` | [CAnimNodePath](/cs2/dumped_data/schema/animgraphlib/CAnimNodePath) | 24 (0x18) | - | - | - |
| `m_networkMode` | [AnimNodeNetworkMode](/cs2/dumped_data/schema/animgraphlib/AnimNodeNetworkMode) | 72 (0x48) | - | - | - |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | - |

## Inherited Fields From CLeafUpdateNode

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CMotionMatchingUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CMotionMatchingUpdateNode) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CTargetWarpUpdateNode"
navbar: dynamic
asidebar: hide
---
# CTargetWarpUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `152 (0x98)`
- Size bytes: `152`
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
| `m_eAngleMode` | [TargetWarpAngleMode\_t](/cs2/dumped_data/schema/animgraphlib/TargetWarpAngleMode_t) | 116 (0x74) | - | - | - |
| `m_hTargetPositionParameter` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 120 (0x78) | - | - | - |
| `m_hTargetUpVectorParameter` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 122 (0x7A) | - | - | - |
| `m_hTargetFacePositionParameter` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 124 (0x7C) | - | - | - |
| `m_hMoveHeadingParameter` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 126 (0x7E) | - | - | - |
| `m_hDesiredMoveHeadingParameter` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 128 (0x80) | - | - | - |
| `m_eCorrectionMethod` | [TargetWarpCorrectionMethod](/cs2/dumped_data/schema/animgraphlib/TargetWarpCorrectionMethod) | 132 (0x84) | - | - | - |
| `m_eTargetWarpTimingMethod` | [TargetWarpTimingMethod](/cs2/dumped_data/schema/animgraphlib/TargetWarpTimingMethod) | 136 (0x88) | - | - | - |
| `m_bTargetFacePositionIsWorldSpace` | [boolean](/cs2/api_reference/lua/base#boolean) | 140 (0x8C) | - | - | - |
| `m_bTargetPositionIsWorldSpace` | [boolean](/cs2/api_reference/lua/base#boolean) | 141 (0x8D) | - | - | - |
| `m_bOnlyWarpWhenTagIsFound` | [boolean](/cs2/api_reference/lua/base#boolean) | 142 (0x8E) | - | - | - |
| `m_bWarpOrientationDuringTranslation` | [boolean](/cs2/api_reference/lua/base#boolean) | 143 (0x8F) | - | - | - |
| `m_bWarpAroundCenter` | [boolean](/cs2/api_reference/lua/base#boolean) | 144 (0x90) | - | - | - |
| `m_flMaxAngle` | [number](/cs2/api_reference/lua/base#number) | 148 (0x94) | - | - | - |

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
| Deadlock | animgraphlib | [CTargetWarpUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CTargetWarpUpdateNode) | class | differs |


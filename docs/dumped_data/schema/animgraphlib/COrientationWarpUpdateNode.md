> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "COrientationWarpUpdateNode"
navbar: dynamic
asidebar: hide
---
# COrientationWarpUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `192 (0xC0)`
- Size bytes: `192`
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
| `m_eMode` | [OrientationWarpMode\_t](/cs2/dumped_data/schema/animgraphlib/OrientationWarpMode_t) | 116 (0x74) | - | - | - |
| `m_hTargetParam` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 120 (0x78) | - | - | - |
| `m_hTargetPositionParam` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 122 (0x7A) | - | - | - |
| `m_hFallbackTargetPositionParam` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 124 (0x7C) | - | - | - |
| `m_eTargetOffsetMode` | [OrientationWarpTargetOffsetMode\_t](/cs2/dumped_data/schema/animgraphlib/OrientationWarpTargetOffsetMode_t) | 128 (0x80) | - | - | - |
| `m_flTargetOffset` | [number](/cs2/api_reference/lua/base#number) | 132 (0x84) | - | - | - |
| `m_hTargetOffsetParam` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 136 (0x88) | - | - | - |
| `m_damping` | [CAnimInputDamping](/cs2/dumped_data/schema/animgraphlib/CAnimInputDamping) | 144 (0x90) | - | - | - |
| `m_eRootMotionSource` | [OrientationWarpRootMotionSource\_t](/cs2/dumped_data/schema/animgraphlib/OrientationWarpRootMotionSource_t) | 168 (0xA8) | - | - | - |
| `m_flMaxRootMotionScale` | [number](/cs2/api_reference/lua/base#number) | 172 (0xAC) | - | - | - |
| `m_bEnablePreferredRotationDirection` | [boolean](/cs2/api_reference/lua/base#boolean) | 176 (0xB0) | - | - | - |
| `m_ePreferredRotationDirection` | [AnimValueSource](/cs2/dumped_data/schema/animgraphlib/AnimValueSource) | 180 (0xB4) | - | - | - |
| `m_flPreferredRotationThreshold` | [number](/cs2/api_reference/lua/base#number) | 184 (0xB8) | - | - | - |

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
| Deadlock | animgraphlib | [COrientationWarpUpdateNode](/deadlock/dumped_data/schema/animgraphlib/COrientationWarpUpdateNode) | class | differs |


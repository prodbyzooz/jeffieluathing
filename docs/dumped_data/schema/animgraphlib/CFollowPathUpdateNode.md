> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CFollowPathUpdateNode"
navbar: dynamic
asidebar: hide
---
# CFollowPathUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `184 (0xB8)`
- Size bytes: `184`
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
| `m_flBlendOutTime` | [number](/cs2/api_reference/lua/base#number) | 116 (0x74) | - | - | - |
| `m_bBlockNonPathMovement` | [boolean](/cs2/api_reference/lua/base#boolean) | 120 (0x78) | - | - | - |
| `m_bStopFeetAtGoal` | [boolean](/cs2/api_reference/lua/base#boolean) | 121 (0x79) | - | - | - |
| `m_bScaleSpeed` | [boolean](/cs2/api_reference/lua/base#boolean) | 122 (0x7A) | - | - | - |
| `m_flScale` | [number](/cs2/api_reference/lua/base#number) | 124 (0x7C) | - | - | - |
| `m_flMinAngle` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | - |
| `m_flMaxAngle` | [number](/cs2/api_reference/lua/base#number) | 132 (0x84) | - | - | - |
| `m_flSpeedScaleBlending` | [number](/cs2/api_reference/lua/base#number) | 136 (0x88) | - | - | - |
| `m_turnDamping` | [CAnimInputDamping](/cs2/dumped_data/schema/animgraphlib/CAnimInputDamping) | 144 (0x90) | - | - | - |
| `m_facingTarget` | [AnimValueSource](/cs2/dumped_data/schema/animgraphlib/AnimValueSource) | 168 (0xA8) | - | - | - |
| `m_hParam` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 172 (0xAC) | - | - | - |
| `m_flTurnToFaceOffset` | [number](/cs2/api_reference/lua/base#number) | 176 (0xB0) | - | - | - |
| `m_bTurnToFace` | [boolean](/cs2/api_reference/lua/base#boolean) | 180 (0xB4) | - | - | - |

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
| Deadlock | animgraphlib | [CFollowPathUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CFollowPathUpdateNode) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMoverUpdateNode"
navbar: dynamic
asidebar: hide
---
# CMoverUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `176 (0xB0)`
- Size bytes: `176`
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
| `m_damping` | [CAnimInputDamping](/cs2/dumped_data/schema/animgraphlib/CAnimInputDamping) | 120 (0x78) | - | - | - |
| `m_facingTarget` | [AnimValueSource](/cs2/dumped_data/schema/animgraphlib/AnimValueSource) | 144 (0x90) | - | - | - |
| `m_hMoveVecParam` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 148 (0x94) | - | - | - |
| `m_hMoveHeadingParam` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 150 (0x96) | - | - | - |
| `m_hTurnToFaceParam` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 152 (0x98) | - | - | - |
| `m_flTurnToFaceOffset` | [number](/cs2/api_reference/lua/base#number) | 156 (0x9C) | - | - | - |
| `m_flTurnToFaceLimit` | [number](/cs2/api_reference/lua/base#number) | 160 (0xA0) | - | - | - |
| `m_bAdditive` | [boolean](/cs2/api_reference/lua/base#boolean) | 164 (0xA4) | - | - | - |
| `m_bApplyMovement` | [boolean](/cs2/api_reference/lua/base#boolean) | 165 (0xA5) | - | - | - |
| `m_bOrientMovement` | [boolean](/cs2/api_reference/lua/base#boolean) | 166 (0xA6) | - | - | - |
| `m_bApplyRotation` | [boolean](/cs2/api_reference/lua/base#boolean) | 167 (0xA7) | - | - | - |
| `m_bLimitOnly` | [boolean](/cs2/api_reference/lua/base#boolean) | 168 (0xA8) | - | - | - |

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
| Deadlock | animgraphlib | [CMoverUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CMoverUpdateNode) | class | differs |


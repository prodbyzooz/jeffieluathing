> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CTargetSelectorUpdateNode"
navbar: dynamic
asidebar: hide
---
# CTargetSelectorUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `160 (0xA0)`
- Size bytes: `160`
- Parent: `CAnimUpdateNodeBase`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CAnimUpdateNodeBase](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_eAngleMode` | [TargetSelectorAngleMode\_t](/cs2/dumped_data/schema/animgraphlib/TargetSelectorAngleMode_t) | 96 (0x60) | - | - | - |
| `m_children` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimUpdateNodeRef](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeRef)&gt; | 104 (0x68) | - | - | - |
| `m_hTargetPosition` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 132 (0x84) | - | - | - |
| `m_hTargetFacePositionParameter` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 134 (0x86) | - | - | - |
| `m_hMoveHeadingParameter` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 136 (0x88) | - | - | - |
| `m_hDesiredMoveHeadingParameter` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 138 (0x8A) | - | - | - |
| `m_bTargetPositionIsWorldSpace` | [boolean](/cs2/api_reference/lua/base#boolean) | 140 (0x8C) | - | - | - |
| `m_bTargetFacePositionIsWorldSpace` | [boolean](/cs2/api_reference/lua/base#boolean) | 141 (0x8D) | - | - | - |
| `m_bEnablePhaseMatching` | [boolean](/cs2/api_reference/lua/base#boolean) | 142 (0x8E) | - | - | - |
| `m_flPhaseMatchingMaxRootMotionSkip` | [number](/cs2/api_reference/lua/base#number) | 144 (0x90) | - | - | - |

## Inherited Fields From CAnimUpdateNodeBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nodePath` | [CAnimNodePath](/cs2/dumped_data/schema/animgraphlib/CAnimNodePath) | 24 (0x18) | - | - | - |
| `m_networkMode` | [AnimNodeNetworkMode](/cs2/dumped_data/schema/animgraphlib/AnimNodeNetworkMode) | 72 (0x48) | - | - | - |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CTargetSelectorUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CTargetSelectorUpdateNode) | class | differs |


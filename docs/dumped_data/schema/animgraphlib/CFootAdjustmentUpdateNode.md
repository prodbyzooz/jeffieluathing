> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CFootAdjustmentUpdateNode"
navbar: dynamic
asidebar: hide
---
# CFootAdjustmentUpdateNode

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
| `m_clips` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 120 (0x78) | - | - | - |
| `m_hBasePoseCacheHandle` | [CPoseHandle](/cs2/dumped_data/schema/animgraphlib/CPoseHandle) | 144 (0x90) | - | - | - |
| `m_facingTarget` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 148 (0x94) | - | - | - |
| `m_flTurnTimeMin` | [number](/cs2/api_reference/lua/base#number) | 152 (0x98) | - | - | - |
| `m_flTurnTimeMax` | [number](/cs2/api_reference/lua/base#number) | 156 (0x9C) | - | - | - |
| `m_flStepHeightMax` | [number](/cs2/api_reference/lua/base#number) | 160 (0xA0) | - | - | - |
| `m_flStepHeightMaxAngle` | [number](/cs2/api_reference/lua/base#number) | 164 (0xA4) | - | - | - |
| `m_bResetChild` | [boolean](/cs2/api_reference/lua/base#boolean) | 168 (0xA8) | - | - | - |
| `m_bAnimationDriven` | [boolean](/cs2/api_reference/lua/base#boolean) | 169 (0xA9) | - | - | - |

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
| Deadlock | animgraphlib | [CFootAdjustmentUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CFootAdjustmentUpdateNode) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CStateMachineUpdateNode"
navbar: dynamic
asidebar: hide
---
# CStateMachineUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `256 (0x0100)`
- Size bytes: `256`
- Parent: `CAnimUpdateNodeBase`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CAnimUpdateNodeBase](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_stateMachine` | [CAnimStateMachineUpdater](/cs2/dumped_data/schema/animgraphlib/CAnimStateMachineUpdater) | 112 (0x70) | - | - | - |
| `m_stateData` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CStateNodeStateData](/cs2/dumped_data/schema/animgraphlib/CStateNodeStateData)&gt; | 200 (0xC8) | - | - | - |
| `m_transitionData` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CStateNodeTransitionData](/cs2/dumped_data/schema/animgraphlib/CStateNodeTransitionData)&gt; | 224 (0xE0) | - | - | - |
| `m_bBlockWaningTags` | [boolean](/cs2/api_reference/lua/base#boolean) | 252 (0xFC) | - | - | - |
| `m_bLockStateWhenWaning` | [boolean](/cs2/api_reference/lua/base#boolean) | 253 (0xFD) | - | - | - |
| `m_bResetWhenActivated` | [boolean](/cs2/api_reference/lua/base#boolean) | 254 (0xFE) | - | - | - |

## Inherited Fields From CAnimUpdateNodeBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nodePath` | [CAnimNodePath](/cs2/dumped_data/schema/animgraphlib/CAnimNodePath) | 24 (0x18) | - | - | - |
| `m_networkMode` | [AnimNodeNetworkMode](/cs2/dumped_data/schema/animgraphlib/AnimNodeNetworkMode) | 72 (0x48) | - | - | - |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CStateMachineUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CStateMachineUpdateNode) | class | differs |


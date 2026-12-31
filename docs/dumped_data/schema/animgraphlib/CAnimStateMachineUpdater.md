> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimStateMachineUpdater"
navbar: dynamic
asidebar: hide
---
# CAnimStateMachineUpdater

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `88 (0x58)`
- Size bytes: `88`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_states` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CStateUpdateData](/cs2/dumped_data/schema/animgraphlib/CStateUpdateData)&gt; | 8 (0x08) | - | - | - |
| `m_transitions` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CTransitionUpdateData](/cs2/dumped_data/schema/animgraphlib/CTransitionUpdateData)&gt; | 32 (0x20) | - | - | - |
| `m_startStateIndex` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CStateMachineComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CStateMachineComponentUpdater) | `m_stateMachine` | animgraphlib | - |
| [CStateMachineUpdateNode](/cs2/dumped_data/schema/animgraphlib/CStateMachineUpdateNode) | `m_stateMachine` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CAnimStateMachineUpdater](/deadlock/dumped_data/schema/animgraphlib/CAnimStateMachineUpdater) | class | differs |


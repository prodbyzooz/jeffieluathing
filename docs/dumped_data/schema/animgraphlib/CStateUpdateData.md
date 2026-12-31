> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CStateUpdateData"
navbar: dynamic
asidebar: hide
---
# CStateUpdateData

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_bIsStartState` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bIsEndState` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bIsPassthrough` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bIsPassthroughRootMotion` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bPreEvaluatePassthroughTransitionPath` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_hScript` | [AnimScriptHandle](/cs2/dumped_data/schema/modellib/AnimScriptHandle) | 8 (0x08) | - | - | - |
| `m_transitionIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 16 (0x10) | - | - | - |
| `m_actions` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CStateActionUpdater](/cs2/dumped_data/schema/animgraphlib/CStateActionUpdater)&gt; | 40 (0x28) | - | - | - |
| `m_stateID` | [AnimStateID](/cs2/dumped_data/schema/modellib/AnimStateID) | 64 (0x40) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimStateMachineUpdater](/cs2/dumped_data/schema/animgraphlib/CAnimStateMachineUpdater) | `m_states` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CStateUpdateData](/deadlock/dumped_data/schema/animgraphlib/CStateUpdateData) | class | differs |


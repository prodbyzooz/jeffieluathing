> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CStateMachineInstanceData"
navbar: dynamic
asidebar: hide
---
# CStateMachineInstanceData

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `28 (0x1C)`
- Size bytes: `28`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flTimeInState` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_currentTransitionIndex` | [value.View](/cs2/api_reference/engine/value#valueview) | 4 (0x04) | - | - | - |
| `m_prevStateIndex` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_scheduledTransitionIndex` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CStateMachineInstanceData](/deadlock/dumped_data/schema/animgraphlib/CStateMachineInstanceData) | class | differs |


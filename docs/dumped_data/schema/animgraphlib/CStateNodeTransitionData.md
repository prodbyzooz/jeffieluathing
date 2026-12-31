> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CStateNodeTransitionData"
navbar: dynamic
asidebar: hide
---
# CStateNodeTransitionData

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
| `m_curve` | [CBlendCurve](/cs2/dumped_data/schema/animgraphlib/CBlendCurve) | 0 (0x00) | - | - | - |
| `m_bReset` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_resetCycleOption` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "3 (offset not encoded by schema)" |
| `m_blendDuration` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | - |
| `m_resetCycleValue` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CStateMachineUpdateNode](/cs2/dumped_data/schema/animgraphlib/CStateMachineUpdateNode) | `m_transitionData` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CStateNodeTransitionData](/deadlock/dumped_data/schema/animgraphlib/CStateNodeTransitionData) | class | differs |


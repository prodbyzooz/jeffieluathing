> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CTransitionUpdateData"
navbar: dynamic
asidebar: hide
---
# CTransitionUpdateData

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `3 (0x03)`
- Size bytes: `3`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_srcStateIndex` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nHandshakeMaskToDisableFirst` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "7 (offset not encoded by schema)" |
| `m_bDisabled` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_destStateIndex` | [number](/cs2/api_reference/lua/base#number) | 1 (0x01) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimStateMachineUpdater](/cs2/dumped_data/schema/animgraphlib/CAnimStateMachineUpdater) | `m_transitions` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CTransitionUpdateData](/deadlock/dumped_data/schema/animgraphlib/CTransitionUpdateData) | class | differs |


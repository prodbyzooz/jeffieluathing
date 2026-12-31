> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EventPostAdvanceTick_t"
navbar: dynamic
asidebar: hide
---
# EventPostAdvanceTick\_t

Schema class in module `engine2`.

## Summary

- Kind: `class`
- Module: `engine2`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `EventSimulate_t`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [EventSimulate\_t](/cs2/dumped_data/schema/engine2/EventSimulate_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nCurrentTick` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_nCurrentTickThisFrame` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_nTotalTicksThisFrame` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_nTotalTicks` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |

## Inherited Fields From EventSimulate\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_LoopState` | [EngineLoopState\_t](/cs2/dumped_data/schema/engine2/EngineLoopState_t) | 0 (0x00) | - | - | - |
| `m_bFirstTick` | [boolean](/cs2/api_reference/lua/base#boolean) | 40 (0x28) | - | - | - |
| `m_bLastTick` | [boolean](/cs2/api_reference/lua/base#boolean) | 41 (0x29) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [EventClientPostAdvanceTick\_t](/cs2/dumped_data/schema/engine2/EventClientPostAdvanceTick_t) | - | engine2 | class |
| [EventServerPostAdvanceTick\_t](/cs2/dumped_data/schema/engine2/EventServerPostAdvanceTick_t) | - | engine2 | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | engine2 | [EventPostAdvanceTick\_t](/deadlock/dumped_data/schema/engine2/EventPostAdvanceTick_t) | class | differs |


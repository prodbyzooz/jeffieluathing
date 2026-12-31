> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EngineLoopState_t"
navbar: dynamic
asidebar: hide
---
# EngineLoopState\_t

Schema class in module `engine2`.

## Summary

- Kind: `class`
- Module: `engine2`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nPlatWindowWidth` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_nPlatWindowHeight` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_nRenderWidth` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_nRenderHeight` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [EventClientFrameSimulate\_t](/cs2/dumped_data/schema/engine2/EventClientFrameSimulate_t) | `m_LoopState` | engine2 | - |
| [EventClientOutput\_t](/cs2/dumped_data/schema/engine2/EventClientOutput_t) | `m_LoopState` | engine2 | - |
| [EventClientPollInput\_t](/cs2/dumped_data/schema/engine2/EventClientPollInput_t) | `m_LoopState` | engine2 | - |
| [EventClientPostOutput\_t](/cs2/dumped_data/schema/engine2/EventClientPostOutput_t) | `m_LoopState` | engine2 | - |
| [EventClientPreOutput\_t](/cs2/dumped_data/schema/engine2/EventClientPreOutput_t) | `m_LoopState` | engine2 | - |
| [EventClientProcessGameInput\_t](/cs2/dumped_data/schema/engine2/EventClientProcessGameInput_t) | `m_LoopState` | engine2 | - |
| [EventClientProcessInput\_t](/cs2/dumped_data/schema/engine2/EventClientProcessInput_t) | `m_LoopState` | engine2 | - |
| [EventSetTime\_t](/cs2/dumped_data/schema/engine2/EventSetTime_t) | `m_LoopState` | engine2 | - |
| [EventSimpleLoopFrameUpdate\_t](/cs2/dumped_data/schema/engine2/EventSimpleLoopFrameUpdate_t) | `m_LoopState` | engine2 | - |
| [EventSimulate\_t](/cs2/dumped_data/schema/engine2/EventSimulate_t) | `m_LoopState` | engine2 | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | engine2 | [EngineLoopState\_t](/deadlock/dumped_data/schema/engine2/EngineLoopState_t) | class | differs |


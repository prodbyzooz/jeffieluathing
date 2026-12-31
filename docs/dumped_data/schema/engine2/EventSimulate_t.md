> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EventSimulate_t"
navbar: dynamic
asidebar: hide
---
# EventSimulate\_t

Schema class in module `engine2`.

## Summary

- Kind: `class`
- Module: `engine2`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_LoopState` | [EngineLoopState\_t](/cs2/dumped_data/schema/engine2/EngineLoopState_t) | 0 (0x00) | - | - | - |
| `m_bFirstTick` | [boolean](/cs2/api_reference/lua/base#boolean) | 40 (0x28) | - | - | - |
| `m_bLastTick` | [boolean](/cs2/api_reference/lua/base#boolean) | 41 (0x29) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [EventAdvanceTick\_t](/cs2/dumped_data/schema/engine2/EventAdvanceTick_t) | - | engine2 | class |
| [EventClientPauseSimulate\_t](/cs2/dumped_data/schema/engine2/EventClientPauseSimulate_t) | - | engine2 | class |
| [EventClientPostSimulate\_t](/cs2/dumped_data/schema/engine2/EventClientPostSimulate_t) | - | engine2 | class |
| [EventClientPreSimulate\_t](/cs2/dumped_data/schema/engine2/EventClientPreSimulate_t) | - | engine2 | class |
| [EventClientSimulate\_t](/cs2/dumped_data/schema/engine2/EventClientSimulate_t) | - | engine2 | class |
| [EventPostAdvanceTick\_t](/cs2/dumped_data/schema/engine2/EventPostAdvanceTick_t) | - | engine2 | class |
| [EventServerBeginSimulate\_t](/cs2/dumped_data/schema/engine2/EventServerBeginSimulate_t) | - | engine2 | class |
| [EventServerPollNetworking\_t](/cs2/dumped_data/schema/engine2/EventServerPollNetworking_t) | - | engine2 | class |
| [EventServerPostSimulate\_t](/cs2/dumped_data/schema/engine2/EventServerPostSimulate_t) | - | engine2 | class |
| [EventServerProcessNetworking\_t](/cs2/dumped_data/schema/engine2/EventServerProcessNetworking_t) | - | engine2 | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | engine2 | [EventSimulate\_t](/deadlock/dumped_data/schema/engine2/EventSimulate_t) | class | differs |


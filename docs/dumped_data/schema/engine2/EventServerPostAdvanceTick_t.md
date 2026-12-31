> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EventServerPostAdvanceTick_t"
navbar: dynamic
asidebar: hide
---
# EventServerPostAdvanceTick\_t

Schema class in module `engine2`.

## Summary

- Kind: `class`
- Module: `engine2`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `EventPostAdvanceTick_t`
- Inherited fields: `7`
- Product: Counter-Strike 2

## Inheritance

- [EventPostAdvanceTick\_t](/cs2/dumped_data/schema/engine2/EventPostAdvanceTick_t) (class)
- [EventSimulate\_t](/cs2/dumped_data/schema/engine2/EventSimulate_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bLastTickBeforeClientUpdate` | [boolean](/cs2/api_reference/lua/base#boolean) | 64 (0x40) | - | - | - |

## Inherited Fields From EventSimulate\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_LoopState` | [EngineLoopState\_t](/cs2/dumped_data/schema/engine2/EngineLoopState_t) | 0 (0x00) | - | - | - |
| `m_bFirstTick` | [boolean](/cs2/api_reference/lua/base#boolean) | 40 (0x28) | - | - | - |
| `m_bLastTick` | [boolean](/cs2/api_reference/lua/base#boolean) | 41 (0x29) | - | - | - |

## Inherited Fields From EventPostAdvanceTick\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nCurrentTick` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_nCurrentTickThisFrame` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_nTotalTicksThisFrame` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_nTotalTicks` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | engine2 | [EventServerPostAdvanceTick\_t](/deadlock/dumped_data/schema/engine2/EventServerPostAdvanceTick_t) | class | differs |


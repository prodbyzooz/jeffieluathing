> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EventServerProcessNetworking_t"
navbar: dynamic
asidebar: hide
---
# EventServerProcessNetworking\_t

Schema class in module `engine2`.

## Summary

- Kind: `class`
- Module: `engine2`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `EventSimulate_t`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [EventSimulate\_t](/cs2/dumped_data/schema/engine2/EventSimulate_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

No fields.

## Inherited Fields From EventSimulate\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_LoopState` | [EngineLoopState\_t](/cs2/dumped_data/schema/engine2/EngineLoopState_t) | 0 (0x00) | - | - | - |
| `m_bFirstTick` | [boolean](/cs2/api_reference/lua/base#boolean) | 40 (0x28) | - | - | - |
| `m_bLastTick` | [boolean](/cs2/api_reference/lua/base#boolean) | 41 (0x29) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | engine2 | [EventServerProcessNetworking\_t](/deadlock/dumped_data/schema/engine2/EventServerProcessNetworking_t) | class | identical |


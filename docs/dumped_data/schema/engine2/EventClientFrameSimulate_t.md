> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EventClientFrameSimulate_t"
navbar: dynamic
asidebar: hide
---
# EventClientFrameSimulate\_t

Schema class in module `engine2`.

## Summary

- Kind: `class`
- Module: `engine2`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_LoopState` | [EngineLoopState\_t](/cs2/dumped_data/schema/engine2/EngineLoopState_t) | 0 (0x00) | - | - | - |
| `m_flRealTime` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_flFrameTime` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_bScheduleSendTickPacket` | [boolean](/cs2/api_reference/lua/base#boolean) | 48 (0x30) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | engine2 | [EventClientFrameSimulate\_t](/deadlock/dumped_data/schema/engine2/EventClientFrameSimulate_t) | class | differs |


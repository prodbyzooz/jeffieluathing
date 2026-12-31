> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EventClientOutput_t"
navbar: dynamic
asidebar: hide
---
# EventClientOutput\_t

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
| `m_flRenderTime` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_flRealTime` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_flRenderFrameTimeUnbounded` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_bRenderOnly` | [boolean](/cs2/api_reference/lua/base#boolean) | 52 (0x34) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | engine2 | [EventClientOutput\_t](/deadlock/dumped_data/schema/engine2/EventClientOutput_t) | class | differs |


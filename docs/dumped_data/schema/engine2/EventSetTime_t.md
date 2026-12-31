> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EventSetTime_t"
navbar: dynamic
asidebar: hide
---
# EventSetTime\_t

Schema class in module `engine2`.

## Summary

- Kind: `class`
- Module: `engine2`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_LoopState` | [EngineLoopState\_t](/cs2/dumped_data/schema/engine2/EngineLoopState_t) | 0 (0x00) | - | - | - |
| `m_nClientOutputFrames` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_flRealTime` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_flRenderTime` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_flRenderFrameTime` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_flRenderFrameTimeUnbounded` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_flRenderFrameTimeUnscaled` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_flTickRemainder` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | engine2 | [EventSetTime\_t](/deadlock/dumped_data/schema/engine2/EventSetTime_t) | class | differs |


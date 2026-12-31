> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EventClientPreOutput_t"
navbar: dynamic
asidebar: hide
---
# EventClientPreOutput\_t

Schema class in module `engine2`.

## Summary

- Kind: `class`
- Module: `engine2`
- Size: `72 (0x48)`
- Size bytes: `72`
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
| `m_flRenderFrameTime` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_flRenderFrameTimeUnbounded` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_flRealTime` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_bRenderOnly` | [boolean](/cs2/api_reference/lua/base#boolean) | 68 (0x44) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [EventClientPreOutputParallelWithServer\_t](/cs2/dumped_data/schema/engine2/EventClientPreOutputParallelWithServer_t) | - | engine2 | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | engine2 | [EventClientPreOutput\_t](/deadlock/dumped_data/schema/engine2/EventClientPreOutput_t) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_IntervalTimer::CursorState_t"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_IntervalTimer::CursorState\_t

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `20 (0x14)`
- Size bytes: `20`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_StartTime` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_EndTime` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flWaitInterval` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flWaitIntervalHigh` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_bCompleteOnNextWake` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulseCell\_IntervalTimer::CursorState\_t](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulseCell_IntervalTimer::CursorState_t) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseBreakpointLocation"
navbar: dynamic
asidebar: hide
---
# CPulseBreakpointLocation

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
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
| `m_NodeID` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_SequencePoint` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | - |
| `m_PortName` | [value.View](/cs2/api_reference/engine/value#valueview) | 24 (0x18) | - | - | - |
| `m_bDeferBreak` | [boolean](/cs2/api_reference/lua/base#boolean) | 40 (0x28) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulseBreakpointLocation](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulseBreakpointLocation) | class | differs |


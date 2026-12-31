> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PulseGraphExecutionHistoryEntry_t"
navbar: dynamic
asidebar: hide
---
# PulseGraphExecutionHistoryEntry\_t

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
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
| `nCursorID` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `nEditorID` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `seqPoint` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | - |
| `flExecTime` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `unFlags` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `tagName` | [value.View](/cs2/api_reference/engine/value#valueview) | 32 (0x20) | - | - | - |
| `childID` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseGraphExecutionHistory](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseGraphExecutionHistory) | `m_vecHistory` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [PulseGraphExecutionHistoryEntry\_t](/deadlock/dumped_data/schema/pulse_runtime_lib/PulseGraphExecutionHistoryEntry_t) | class | differs |


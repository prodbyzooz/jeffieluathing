> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseGraphExecutionHistory"
navbar: dynamic
asidebar: hide
---
# CPulseGraphExecutionHistory

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `120 (0x78)`
- Size bytes: `120`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nInstanceID` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_strFileName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_vecHistory` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[PulseGraphExecutionHistoryEntry\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseGraphExecutionHistoryEntry_t)&gt; | 16 (0x10) | - | - | - |
| `m_mapCellDesc` | [value.View](/cs2/api_reference/engine/value#valueview) | 40 (0x28) | - | - | - |
| `m_mapCursorDesc` | [value.View](/cs2/api_reference/engine/value#valueview) | 80 (0x50) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulseGraphExecutionHistory](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulseGraphExecutionHistory) | class | differs |


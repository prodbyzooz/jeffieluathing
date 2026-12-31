> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulse_InstructionDebug"
navbar: dynamic
asidebar: hide
---
# CPulse\_InstructionDebug

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nFlowNodeID` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nValueNodeID` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_SequencePointName` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulse\_Chunk](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_Chunk) | `m_InstructionDebugInfos` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulse\_InstructionDebug](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulse_InstructionDebug) | class | differs |


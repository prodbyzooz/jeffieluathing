> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulse_InvokeBinding"
navbar: dynamic
asidebar: hide
---
# CPulse\_InvokeBinding

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `176 (0xB0)`
- Size bytes: `176`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_RegisterMap` | [PulseRegisterMap\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseRegisterMap_t) | 0 (0x00) | - | - | - |
| `m_FuncName` | [value.View](/cs2/api_reference/engine/value#valueview) | 48 (0x30) | - | - | - |
| `m_nCellIndex` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_nSrcChunk` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |
| `m_nSrcInstruction` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseGraphDef](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseGraphDef) | `m_InvokeBindings` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulse\_InvokeBinding](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulse_InvokeBinding) | class | differs |


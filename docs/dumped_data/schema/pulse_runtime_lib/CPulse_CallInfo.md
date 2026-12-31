> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulse_CallInfo"
navbar: dynamic
asidebar: hide
---
# CPulse\_CallInfo

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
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
| `m_PortName` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_nEditorNodeID` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_RegisterMap` | [PulseRegisterMap\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseRegisterMap_t) | 24 (0x18) | - | - | - |
| `m_CallMethodID` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_nSrcChunk` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |
| `m_nSrcInstruction` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_nBreakDestChunk` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |
| `m_nBreakDestInstruction` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseGraphDef](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseGraphDef) | `m_CallInfos` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulse\_CallInfo](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulse_CallInfo) | class | differs |


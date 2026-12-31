> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulse_RegisterInfo"
navbar: dynamic
asidebar: hide
---
# CPulse\_RegisterInfo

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
| `m_nReg` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_Type` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | - |
| `m_OriginName` | [value.View](/cs2/api_reference/engine/value#valueview) | 32 (0x20) | - | - | - |
| `m_nWrittenByInstruction` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |
| `m_nLastReadByInstruction` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulse\_Chunk](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_Chunk) | `m_Registers` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulse\_RegisterInfo](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulse_RegisterInfo) | class | differs |


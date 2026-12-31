> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PGDInstruction_t"
navbar: dynamic
asidebar: hide
---
# PGDInstruction\_t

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
| `m_nCode` | [PulseInstructionCode\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseInstructionCode_t) | 0 (0x00) | - | - | - |
| `m_nVar` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_nReg0` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_nReg1` | [number](/cs2/api_reference/lua/base#number) | 10 (0x0A) | - | - | - |
| `m_nReg2` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_nInvokeBindingIndex` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nChunk` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_nDestInstruction` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_nCallInfoIndex` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_nConstIdx` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_nDomainValueIdx` | [number](/cs2/api_reference/lua/base#number) | 34 (0x22) | - | - | - |
| `m_nBlackboardReferenceIdx` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_nTempVarIdx` | [number](/cs2/api_reference/lua/base#number) | 38 (0x26) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulse\_Chunk](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_Chunk) | `m_Instructions` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [PGDInstruction\_t](/deadlock/dumped_data/schema/pulse_runtime_lib/PGDInstruction_t) | class | differs |


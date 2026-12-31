> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulse_Chunk"
navbar: dynamic
asidebar: hide
---
# CPulse\_Chunk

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
| `m_Instructions` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[PGDInstruction\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PGDInstruction_t)&gt; | 0 (0x00) | - | - | - |
| `m_Registers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CPulse\_RegisterInfo](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_RegisterInfo)&gt; | 16 (0x10) | - | - | - |
| `m_InstructionDebugInfos` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CPulse\_InstructionDebug](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_InstructionDebug)&gt; | 32 (0x20) | - | - | - |
| `m_nTempVarBank` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseGraphDef](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseGraphDef) | `m_Chunks` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulse\_Chunk](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulse_Chunk) | class | differs |


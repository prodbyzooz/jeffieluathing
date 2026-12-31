> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_Inflow_Method"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_Inflow\_Method

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `192 (0xC0)`
- Size bytes: `192`
- Parent: `CPulseCell_Inflow_BaseEntrypoint`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CPulseCell\_Inflow\_BaseEntrypoint](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Inflow_BaseEntrypoint) (class)
- [CPulseCell\_BaseFlow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseFlow) (class)
- [CPulseCell\_Base](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Base) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_MethodName` | [value.View](/cs2/api_reference/engine/value#valueview) | 128 (0x80) | - | - | - |
| `m_Description` | [string](/cs2/api_reference/lua/base#string) | 144 (0x90) | - | - | - |
| `m_bIsPublic` | [boolean](/cs2/api_reference/lua/base#boolean) | 152 (0x98) | - | - | - |
| `m_Args` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CPulseRuntimeMethodArg](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseRuntimeMethodArg)&gt; | 160 (0xA0) | - | - | - |
| `m_ReturnValues` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CPulseRuntimeMethodArg](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseRuntimeMethodArg)&gt; | 176 (0xB0) | - | - | - |

## Inherited Fields From CPulseCell\_Base

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nEditorNodeID` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MFgdFromSchemaCompletelySkipField` |

## Inherited Fields From CPulseCell\_BaseFlow

No fields.

## Inherited Fields From CPulseCell\_Inflow\_BaseEntrypoint

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_EntryChunk` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_RegisterMap` | [PulseRegisterMap\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseRegisterMap_t) | 80 (0x50) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulseCell\_Inflow\_Method](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulseCell_Inflow_Method) | class | differs |


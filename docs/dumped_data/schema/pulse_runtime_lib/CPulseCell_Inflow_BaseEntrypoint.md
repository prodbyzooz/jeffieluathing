> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_Inflow_BaseEntrypoint"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_Inflow\_BaseEntrypoint

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `128 (0x80)`
- Size bytes: `128`
- Parent: `CPulseCell_BaseFlow`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CPulseCell\_BaseFlow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseFlow) (class)
- [CPulseCell\_Base](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Base) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_EntryChunk` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_RegisterMap` | [PulseRegisterMap\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseRegisterMap_t) | 80 (0x50) | - | - | - |

## Inherited Fields From CPulseCell\_Base

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nEditorNodeID` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MFgdFromSchemaCompletelySkipField` |

## Inherited Fields From CPulseCell\_BaseFlow

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseCell\_Inflow\_EntOutputHandler](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Inflow_EntOutputHandler) | - | pulse\_runtime\_lib | class |
| [CPulseCell\_Inflow\_EventHandler](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Inflow_EventHandler) | - | pulse\_runtime\_lib | class |
| [CPulseCell\_Inflow\_GraphHook](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Inflow_GraphHook) | - | pulse\_runtime\_lib | class |
| [CPulseCell\_Inflow\_Method](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Inflow_Method) | - | pulse\_runtime\_lib | class |
| [CPulseCell\_Inflow\_ObservableVariableListener](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Inflow_ObservableVariableListener) | - | pulse\_runtime\_lib | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulseCell\_Inflow\_BaseEntrypoint](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulseCell_Inflow_BaseEntrypoint) | class | differs |


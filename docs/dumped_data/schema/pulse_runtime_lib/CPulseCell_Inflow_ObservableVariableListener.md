> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_Inflow_ObservableVariableListener"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_Inflow\_ObservableVariableListener

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `136 (0x88)`
- Size bytes: `136`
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
| `m_nBlackboardReference` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | - |
| `m_bSelfReference` | [boolean](/cs2/api_reference/lua/base#boolean) | 130 (0x82) | - | - | - |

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
| Deadlock | pulse\_runtime\_lib | [CPulseCell\_Inflow\_ObservableVariableListener](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulseCell_Inflow_ObservableVariableListener) | class | differs |


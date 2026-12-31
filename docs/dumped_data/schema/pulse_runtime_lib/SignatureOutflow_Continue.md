> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SignatureOutflow_Continue"
navbar: dynamic
asidebar: hide
---
# SignatureOutflow\_Continue

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `CPulse_OutflowConnection`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [CPulse\_OutflowConnection](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_OutflowConnection) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

No fields.

## Inherited Fields From CPulse\_OutflowConnection

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_SourceOutflowName` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_nDestChunk` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nInstruction` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_OutflowRegisterMap` | [PulseRegisterMap\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseRegisterMap_t) | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseCell\_IntervalTimer](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_IntervalTimer) | `m_OnInterval` | pulse\_runtime\_lib | - |
| [CPulseCell\_Test\_MultiOutflow\_WithParams](/cs2/dumped_data/schema/pulse_system/CPulseCell_Test_MultiOutflow_WithParams) | `m_Out1` | pulse\_system | - |
| [CPulseCell\_Test\_MultiOutflow\_WithParams](/cs2/dumped_data/schema/pulse_system/CPulseCell_Test_MultiOutflow_WithParams) | `m_Out2` | pulse\_system | - |
| [CPulseCell\_Test\_MultiOutflow\_WithParams\_Yielding](/cs2/dumped_data/schema/pulse_system/CPulseCell_Test_MultiOutflow_WithParams_Yielding) | `m_Out1` | pulse\_system | - |
| [CPulseCell\_Test\_MultiOutflow\_WithParams\_Yielding](/cs2/dumped_data/schema/pulse_system/CPulseCell_Test_MultiOutflow_WithParams_Yielding) | `m_AsyncChild1` | pulse\_system | - |
| [CPulseCell\_Test\_MultiOutflow\_WithParams\_Yielding](/cs2/dumped_data/schema/pulse_system/CPulseCell_Test_MultiOutflow_WithParams_Yielding) | `m_AsyncChild2` | pulse\_system | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [SignatureOutflow\_Continue](/deadlock/dumped_data/schema/pulse_runtime_lib/SignatureOutflow_Continue) | class | identical |


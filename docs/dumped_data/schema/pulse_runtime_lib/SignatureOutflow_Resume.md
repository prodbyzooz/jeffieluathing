> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SignatureOutflow_Resume"
navbar: dynamic
asidebar: hide
---
# SignatureOutflow\_Resume

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `CPulse_ResumePoint`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [CPulse\_ResumePoint](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_ResumePoint) (class)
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

## Inherited Fields From CPulse\_ResumePoint

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseCell\_Outflow\_ListenForEntityOutput](/cs2/dumped_data/schema/server/CPulseCell_Outflow_ListenForEntityOutput) | `m_OnFired` | server | - |
| [CPulseCell\_Test\_MultiOutflow\_WithParams\_Yielding](/cs2/dumped_data/schema/pulse_system/CPulseCell_Test_MultiOutflow_WithParams_Yielding) | `m_YieldResume1` | pulse\_system | - |
| [CPulseCell\_Test\_MultiOutflow\_WithParams\_Yielding](/cs2/dumped_data/schema/pulse_system/CPulseCell_Test_MultiOutflow_WithParams_Yielding) | `m_YieldResume2` | pulse\_system | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [SignatureOutflow\_Resume](/deadlock/dumped_data/schema/pulse_runtime_lib/SignatureOutflow_Resume) | class | identical |


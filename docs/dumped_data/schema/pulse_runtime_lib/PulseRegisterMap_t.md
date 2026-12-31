> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PulseRegisterMap_t"
navbar: dynamic
asidebar: hide
---
# PulseRegisterMap\_t

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Inparams` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_InparamsWhichCanBeMoved` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | - |
| `m_Outparams` | [value.View](/cs2/api_reference/engine/value#valueview) | 32 (0x20) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulse\_CallInfo](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_CallInfo) | `m_RegisterMap` | pulse\_runtime\_lib | - |
| [CPulse\_InvokeBinding](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_InvokeBinding) | `m_RegisterMap` | pulse\_runtime\_lib | - |
| [CPulse\_OutflowConnection](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_OutflowConnection) | `m_OutflowRegisterMap` | pulse\_runtime\_lib | - |
| [CPulseCell\_Inflow\_BaseEntrypoint](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Inflow_BaseEntrypoint) | `m_RegisterMap` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [PulseRegisterMap\_t](/deadlock/dumped_data/schema/pulse_runtime_lib/PulseRegisterMap_t) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PulseNodeDynamicOutflows_t::DynamicOutflow_t"
navbar: dynamic
asidebar: hide
---
# PulseNodeDynamicOutflows\_t::DynamicOutflow\_t

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_OutflowID` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_Connection` | [CPulse\_OutflowConnection](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_OutflowConnection) | 8 (0x08) | - | - | `MFgdFromSchemaCompletelySkipField` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PulseNodeDynamicOutflows\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseNodeDynamicOutflows_t) | `m_Outflows` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [PulseNodeDynamicOutflows\_t::DynamicOutflow\_t](/deadlock/dumped_data/schema/pulse_runtime_lib/PulseNodeDynamicOutflows_t::DynamicOutflow_t) | class | differs |


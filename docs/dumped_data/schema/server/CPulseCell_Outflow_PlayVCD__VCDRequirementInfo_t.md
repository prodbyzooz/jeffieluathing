> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_Outflow_PlayVCD::VCDRequirementInfo_t"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_Outflow\_PlayVCD::VCDRequirementInfo\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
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
| `m_nEventID` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_Outflow` | [CPulse\_OutflowConnection](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_OutflowConnection) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseCell\_Outflow\_PlayVCD](/cs2/dumped_data/schema/server/CPulseCell_Outflow_PlayVCD) | `m_OutRequirements` | server | - |


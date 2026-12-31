> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulse_OutputConnection"
navbar: dynamic
asidebar: hide
---
# CPulse\_OutputConnection

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_SourceOutput` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_TargetEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | - |
| `m_TargetInput` | [value.View](/cs2/api_reference/engine/value#valueview) | 32 (0x20) | - | - | - |
| `m_Param` | [value.View](/cs2/api_reference/engine/value#valueview) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseGraphDef](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseGraphDef) | `m_OutputConnections` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulse\_OutputConnection](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulse_OutputConnection) | class | differs |


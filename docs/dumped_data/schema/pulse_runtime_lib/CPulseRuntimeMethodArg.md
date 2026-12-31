> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseRuntimeMethodArg"
navbar: dynamic
asidebar: hide
---
# CPulseRuntimeMethodArg

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `128 (0x80)`
- Size bytes: `128`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Name` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_Description` | [string](/cs2/api_reference/lua/base#string) | 56 (0x38) | - | - | - |
| `m_Type` | [value.View](/cs2/api_reference/engine/value#valueview) | 64 (0x40) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulse\_PublicOutput](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_PublicOutput) | `m_Args` | pulse\_runtime\_lib | - |
| [CPulseCell\_Inflow\_Method](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Inflow_Method) | `m_Args` | pulse\_runtime\_lib | - |
| [CPulseCell\_Inflow\_Method](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Inflow_Method) | `m_ReturnValues` | pulse\_runtime\_lib | - |
| [CPulseCell\_Step\_CallExternalMethod](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Step_CallExternalMethod) | `m_ExpectedArgs` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulseRuntimeMethodArg](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulseRuntimeMethodArg) | class | differs |


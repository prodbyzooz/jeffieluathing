> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulse_TempVarInfo"
navbar: dynamic
asidebar: hide
---
# CPulse\_TempVarInfo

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
| `m_Name` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_Type` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | - |
| `m_nEditorNodeID` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_bIsObservable` | [boolean](/cs2/api_reference/lua/base#boolean) | 44 (0x2C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulse\_TempVarBankDefinition](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_TempVarBankDefinition) | `m_TempVars` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulse\_TempVarInfo](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulse_TempVarInfo) | class | differs |


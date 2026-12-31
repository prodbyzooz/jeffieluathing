> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulse_Variable"
navbar: dynamic
asidebar: hide
---
# CPulse\_Variable

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Name` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_Description` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_Type` | [value.View](/cs2/api_reference/engine/value#valueview) | 24 (0x18) | - | - | - |
| `m_DefaultValue` | [value.View](/cs2/api_reference/engine/value#valueview) | 48 (0x30) | - | - | - |
| `m_nKeysSource` | [PulseVariableKeysSource\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseVariableKeysSource_t) | 68 (0x44) | - | - | - |
| `m_bIsPublicBlackboardVariable` | [boolean](/cs2/api_reference/lua/base#boolean) | 72 (0x48) | - | - | - |
| `m_bIsObservable` | [boolean](/cs2/api_reference/lua/base#boolean) | 73 (0x49) | - | - | - |
| `m_nEditorNodeID` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |
| `m_Metadata` | [value.View](/cs2/api_reference/engine/value#valueview) | 80 (0x50) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseGraphDef](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseGraphDef) | `m_Vars` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulse\_Variable](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulse_Variable) | class | differs |


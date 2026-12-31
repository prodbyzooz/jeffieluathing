> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulse_DomainValue"
navbar: dynamic
asidebar: hide
---
# CPulse\_DomainValue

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
| `m_nType` | [PulseDomainValueType\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseDomainValueType_t) | 0 (0x00) | - | - | - |
| `m_Value` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | - |
| `m_RequiredRuntimeType` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseGraphDef](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseGraphDef) | `m_DomainValues` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulse\_DomainValue](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulse_DomainValue) | class | differs |


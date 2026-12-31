> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulse_BlackboardReference"
navbar: dynamic
asidebar: hide
---
# CPulse\_BlackboardReference

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hBlackboardResource` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_BlackboardResource` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | - |
| `m_nNodeID` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_NodeName` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseGraphDef](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseGraphDef) | `m_BlackboardReferences` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulse\_BlackboardReference](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulse_BlackboardReference) | class | differs |


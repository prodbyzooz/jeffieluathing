> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_Timeline::TimelineEvent_t"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_Timeline::TimelineEvent\_t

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
| `m_flTimeFromPrevious` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_EventOutflow` | [CPulse\_OutflowConnection](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_OutflowConnection) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseCell\_Timeline](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Timeline) | `m_TimelineEvents` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulseCell\_Timeline::TimelineEvent\_t](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulseCell_Timeline::TimelineEvent_t) | class | differs |


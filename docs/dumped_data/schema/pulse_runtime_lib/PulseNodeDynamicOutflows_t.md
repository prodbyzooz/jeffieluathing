> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PulseNodeDynamicOutflows_t"
navbar: dynamic
asidebar: hide
---
# PulseNodeDynamicOutflows\_t

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Outflows` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[PulseNodeDynamicOutflows\_t.DynamicOutflow\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseNodeDynamicOutflows_t::DynamicOutflow_t)&gt; | 0 (0x00) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseCell\_PlaySequence](/cs2/dumped_data/schema/client/CPulseCell_PlaySequence) | `m_PulseAnimEvents` | client | - |
| [CPulseCell\_PlaySequence](/cs2/dumped_data/schema/server/CPulseCell_PlaySequence) | `m_PulseAnimEvents` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [PulseNodeDynamicOutflows\_t](/deadlock/dumped_data/schema/pulse_runtime_lib/PulseNodeDynamicOutflows_t) | class | differs |


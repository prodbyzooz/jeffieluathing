> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PulseSelectorOutflowList_t"
navbar: dynamic
asidebar: hide
---
# PulseSelectorOutflowList\_t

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
| `m_Outflows` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[OutflowWithRequirements\_t](/cs2/dumped_data/schema/pulse_runtime_lib/OutflowWithRequirements_t)&gt; | 0 (0x00) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseCell\_InlineNodeSkipSelector](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_InlineNodeSkipSelector) | `m_PassOutflow` | pulse\_runtime\_lib | - |
| [CPulseCell\_PickBestOutflowSelector](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_PickBestOutflowSelector) | `m_OutflowList` | pulse\_runtime\_lib | - |
| [CPulseCell\_ExampleSelector](/cs2/dumped_data/schema/pulse_system/CPulseCell_ExampleSelector) | `m_OutflowList` | pulse\_system | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [PulseSelectorOutflowList\_t](/deadlock/dumped_data/schema/pulse_runtime_lib/PulseSelectorOutflowList_t) | class | differs |


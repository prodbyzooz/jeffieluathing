> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "OutflowWithRequirements_t"
navbar: dynamic
asidebar: hide
---
# OutflowWithRequirements\_t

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
| `m_Connection` | [CPulse\_OutflowConnection](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_OutflowConnection) | 0 (0x00) | - | - | - |
| `m_DestinationFlowNodeID` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_RequirementNodeIDs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 80 (0x50) | - | - | - |
| `m_nCursorStateBlockIndex` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 104 (0x68) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PulseSelectorOutflowList\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseSelectorOutflowList_t) | `m_Outflows` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [OutflowWithRequirements\_t](/deadlock/dumped_data/schema/pulse_runtime_lib/OutflowWithRequirements_t) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_Outflow_CycleShuffled"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_Outflow\_CycleShuffled

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `CPulseCell_BaseFlow`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CPulseCell\_BaseFlow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseFlow) (class)
- [CPulseCell\_Base](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Base) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Outputs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CPulse\_OutflowConnection](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_OutflowConnection)&gt; | 72 (0x48) | - | - | - |

## Inherited Fields From CPulseCell\_Base

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nEditorNodeID` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MFgdFromSchemaCompletelySkipField` |

## Inherited Fields From CPulseCell\_BaseFlow

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulseCell\_Outflow\_CycleShuffled](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulseCell_Outflow_CycleShuffled) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_PickBestOutflowSelector"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_PickBestOutflowSelector

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `104 (0x68)`
- Size bytes: `104`
- Parent: `CPulseCell_BaseFlow`
- Inherited fields: `1`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Select Best Exit"
- `MPropertyDescription`: "Evaluate the requirements of each connected node"
- `MPulseEditorHeaderIcon`: "tools/images/pulse\_editor/requirements.png"
- `MPulseEditorCanvasItemSpecKV3`: "\{ className='IsControlFlowNode AllOutflowsInSpecialSection IsSelectorNode' create\_special\_outflows\_section=true \}"

## Inheritance

- [CPulseCell\_BaseFlow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseFlow) (class)
- [CPulseCell\_Base](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Base) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nCheckType` | [PulseBestOutflowRules\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseBestOutflowRules_t) | 72 (0x48) | - | - | - |
| `m_OutflowList` | [PulseSelectorOutflowList\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseSelectorOutflowList_t) | 80 (0x50) | - | - | - |

## Inherited Fields From CPulseCell\_Base

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nEditorNodeID` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MFgdFromSchemaCompletelySkipField` |

## Inherited Fields From CPulseCell\_BaseFlow

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulseCell\_PickBestOutflowSelector](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulseCell_PickBestOutflowSelector) | class | differs |


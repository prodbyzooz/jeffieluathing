> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_ExampleSelector"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_ExampleSelector

Schema class in module `pulse_system`.

## Summary

- Kind: `class`
- Module: `pulse_system`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `CPulseCell_BaseFlow`
- Inherited fields: `1`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Select Example Criteria"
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
| `m_OutflowList` | [PulseSelectorOutflowList\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseSelectorOutflowList_t) | 72 (0x48) | - | - | - |

## Inherited Fields From CPulseCell\_Base

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nEditorNodeID` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MFgdFromSchemaCompletelySkipField` |

## Inherited Fields From CPulseCell\_BaseFlow

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_system | [CPulseCell\_ExampleSelector](/deadlock/dumped_data/schema/pulse_system/CPulseCell_ExampleSelector) | class | differs |


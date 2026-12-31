> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_Outflow_TestRandomYesNo"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_Outflow\_TestRandomYesNo

Schema class in module `pulse_system`.

## Summary

- Kind: `class`
- Module: `pulse_system`
- Size: `216 (0xD8)`
- Size bytes: `216`
- Parent: `CPulseCell_BaseFlow`
- Inherited fields: `1`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "\[Test\] Random Yes/No Outflow"
- `MPropertyDescription`: "Test node that randomly picks between two outflows."

## Inheritance

- [CPulseCell\_BaseFlow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseFlow) (class)
- [CPulseCell\_Base](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Base) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Yes` | [CPulse\_OutflowConnection](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_OutflowConnection) | 72 (0x48) | - | - | `MPropertyFriendlyName`: "Yes"<br />`MPropertyDescription`: "Randomly taken half of the time" |
| `m_No` | [CPulse\_OutflowConnection](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_OutflowConnection) | 144 (0x90) | - | - | `MPropertyFriendlyName`: "No"<br />`MPropertyDescription`: "Randomly taken half of the time" |

## Inherited Fields From CPulseCell\_Base

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nEditorNodeID` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MFgdFromSchemaCompletelySkipField` |

## Inherited Fields From CPulseCell\_BaseFlow

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_system | [CPulseCell\_Outflow\_TestRandomYesNo](/deadlock/dumped_data/schema/pulse_system/CPulseCell_Outflow_TestRandomYesNo) | class | differs |


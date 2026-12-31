> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_InlineNodeSkipSelector"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_InlineNodeSkipSelector

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `176 (0xB0)`
- Size bytes: `176`
- Parent: `CPulseCell_BaseFlow`
- Inherited fields: `1`
- Product: Counter-Strike 2

### Metadata

- `MPulseFunctionHiddenInTool`

## Inheritance

- [CPulseCell\_BaseFlow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseFlow) (class)
- [CPulseCell\_Base](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Base) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nFlowNodeID` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_bAnd` | [boolean](/cs2/api_reference/lua/base#boolean) | 76 (0x4C) | - | - | - |
| `m_PassOutflow` | [PulseSelectorOutflowList\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseSelectorOutflowList_t) | 80 (0x50) | - | - | - |
| `m_FailOutflow` | [CPulse\_OutflowConnection](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_OutflowConnection) | 104 (0x68) | - | - | - |

## Inherited Fields From CPulseCell\_Base

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nEditorNodeID` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MFgdFromSchemaCompletelySkipField` |

## Inherited Fields From CPulseCell\_BaseFlow

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulseCell\_InlineNodeSkipSelector](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulseCell_InlineNodeSkipSelector) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_WaitForCursorsWithTagBase"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_WaitForCursorsWithTagBase

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `296 (0x0128)`
- Size bytes: `296`
- Parent: `CPulseCell_BaseYieldingInflow`
- Inherited fields: `3`
- Product: Counter-Strike 2

### Metadata

- `MPulseEditorCanvasItemSpecKV3`: "\{ className = 'IsControlFlowNode' \}"

## Inheritance

- [CPulseCell\_BaseYieldingInflow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseYieldingInflow) (class)
- [CPulseCell\_BaseFlow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseFlow) (class)
- [CPulseCell\_Base](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Base) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nCursorsAllowedToWait` | [number](/cs2/api_reference/lua/base#number) | 216 (0xD8) | - | - | `MPropertyDescription`: "Any extra waiting cursors will be terminated. -1 for infinite cursors." |
| `m_WaitComplete` | [CPulse\_ResumePoint](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_ResumePoint) | 224 (0xE0) | - | - | - |

## Inherited Fields From CPulseCell\_Base

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nEditorNodeID` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MFgdFromSchemaCompletelySkipField` |

## Inherited Fields From CPulseCell\_BaseFlow

No fields.

## Inherited Fields From CPulseCell\_BaseYieldingInflow

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_BaseFlow_OnAfterCancel` | [CPulse\_ResumePoint](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_ResumePoint) | 72 (0x48) | - | - | `MPulseFGDSkipField` |
| `m_BaseFlow_WhileActive` | [CPulse\_ResumePoint](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_ResumePoint) | 144 (0x90) | - | - | `MPulseFGDSkipField` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseCell\_CursorQueue](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_CursorQueue) | - | pulse\_runtime\_lib | class |
| [CPulseCell\_WaitForCursorsWithTag](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_WaitForCursorsWithTag) | - | pulse\_runtime\_lib | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulseCell\_WaitForCursorsWithTagBase](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulseCell_WaitForCursorsWithTagBase) | class | differs |


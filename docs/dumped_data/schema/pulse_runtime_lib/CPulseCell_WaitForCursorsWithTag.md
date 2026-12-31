> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_WaitForCursorsWithTag"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_WaitForCursorsWithTag

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `304 (0x0130)`
- Size bytes: `304`
- Parent: `CPulseCell_WaitForCursorsWithTagBase`
- Inherited fields: `5`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Wait For Cursors With Tag"
- `MPropertyDescription`: "Causes this execution cursor to wait for the completion of other cursors with the given tag. Can optionally kill the tag while waiting."
- `MPulseEditorHeaderIcon`: "tools/images/pulse\_editor/cursor\_tag.png"

## Inheritance

- [CPulseCell\_WaitForCursorsWithTagBase](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_WaitForCursorsWithTagBase) (class)
- [CPulseCell\_BaseYieldingInflow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseYieldingInflow) (class)
- [CPulseCell\_BaseFlow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseFlow) (class)
- [CPulseCell\_Base](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Base) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bTagSelfWhenComplete` | [boolean](/cs2/api_reference/lua/base#boolean) | 296 (0x0128) | - | - | `MPropertyDescription`: "Apply the same tag we're waiting on to the resulting cursor upon wait completion. Can be used to wait on our result cursor with the same tag." |
| `m_nDesiredKillPriority` | [PulseCursorCancelPriority\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseCursorCancelPriority_t) | 300 (0x012C) | - | - | `MPropertyDescription`: "When we start waiting, how should we handle existing cursors?" |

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

## Inherited Fields From CPulseCell\_WaitForCursorsWithTagBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nCursorsAllowedToWait` | [number](/cs2/api_reference/lua/base#number) | 216 (0xD8) | - | - | `MPropertyDescription`: "Any extra waiting cursors will be terminated. -1 for infinite cursors." |
| `m_WaitComplete` | [CPulse\_ResumePoint](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_ResumePoint) | 224 (0xE0) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulseCell\_WaitForCursorsWithTag](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulseCell_WaitForCursorsWithTag) | class | differs |


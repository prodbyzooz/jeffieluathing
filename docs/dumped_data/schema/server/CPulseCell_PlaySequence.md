> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_PlaySequence"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_PlaySequence

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `320 (0x0140)`
- Size bytes: `320`
- Parent: `CPulseCell_BaseYieldingInflow`
- Inherited fields: `3`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Play Sequence"
- `MPropertyDescription`: "Play the specified animation sequence on a NON-ANIMGRAPH entity, and wait for it to complete."

## Inheritance

- [CPulseCell\_BaseYieldingInflow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseYieldingInflow) (class)
- [CPulseCell\_BaseFlow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseFlow) (class)
- [CPulseCell\_Base](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Base) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_SequenceName` | [string](/cs2/api_reference/lua/base#string) | 216 (0xD8) | - | - | `MPropertyAttributeSuggestionName`: "pulse\_model\_sequence\_name" |
| `m_PulseAnimEvents` | [PulseNodeDynamicOutflows\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseNodeDynamicOutflows_t) | 224 (0xE0) | - | - | - |
| `m_OnFinished` | [CPulse\_ResumePoint](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_ResumePoint) | 248 (0xF8) | - | - | - |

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

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CPulseCell\_PlaySequence](/cs2/dumped_data/schema/client/CPulseCell_PlaySequence) | class | - |
| Deadlock | server | [CPulseCell\_PlaySequence](/deadlock/dumped_data/schema/server/CPulseCell_PlaySequence) | class | differs |


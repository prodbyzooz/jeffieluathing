> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_TestYieldWithObservables"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_TestYieldWithObservables

Schema class in module `pulse_system`.

## Summary

- Kind: `class`
- Module: `pulse_system`
- Size: `592 (0x0250)`
- Size bytes: `592`
- Parent: `CPulseCell_BaseYieldingInflow`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CPulseCell\_BaseYieldingInflow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseYieldingInflow) (class)
- [CPulseCell\_BaseFlow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseFlow) (class)
- [CPulseCell\_Base](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Base) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flWatchForFloatValue` | [number](/cs2/api_reference/lua/base#number) | 216 (0xD8) | - | - | - |
| `m_LiveFloatValue` | [value.View](/cs2/api_reference/engine/value#valueview) | 224 (0xE0) | - | - | - |
| `m_WatchForStringValue` | [string](/cs2/api_reference/lua/base#string) | 368 (0x0170) | - | - | - |
| `m_LiveStringValue` | [value.View](/cs2/api_reference/engine/value#valueview) | 376 (0x0178) | - | - | - |
| `m_WakeResume` | [CPulse\_ResumePoint](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_ResumePoint) | 520 (0x0208) | - | - | - |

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
| Deadlock | pulse\_system | [CPulseCell\_TestYieldWithObservables](/deadlock/dumped_data/schema/pulse_system/CPulseCell_TestYieldWithObservables) | class | differs |


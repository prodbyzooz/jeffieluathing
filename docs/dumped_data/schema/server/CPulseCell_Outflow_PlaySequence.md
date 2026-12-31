> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_Outflow_PlaySequence"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_Outflow\_PlaySequence

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `320 (0x0140)`
- Size bytes: `320`
- Parent: `CPulseCell_Outflow_PlaySceneBase`
- Inherited fields: `5`
- Product: Counter-Strike 2

## Inheritance

- [CPulseCell\_Outflow\_PlaySceneBase](/cs2/dumped_data/schema/server/CPulseCell_Outflow_PlaySceneBase) (class)
- [CPulseCell\_BaseYieldingInflow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseYieldingInflow) (class)
- [CPulseCell\_BaseFlow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseFlow) (class)
- [CPulseCell\_Base](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Base) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_ParamSequenceName` | [string](/cs2/api_reference/lua/base#string) | 312 (0x0138) | - | - | - |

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

## Inherited Fields From CPulseCell\_Outflow\_PlaySceneBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_OnFinished` | [CPulse\_ResumePoint](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_ResumePoint) | 216 (0xD8) | - | - | - |
| `m_Triggers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CPulse\_OutflowConnection](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_OutflowConnection)&gt; | 288 (0x0120) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CPulseCell\_Outflow\_PlaySequence](/deadlock/dumped_data/schema/server/CPulseCell_Outflow_PlaySequence) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_Outflow_PlayVCD"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_Outflow\_PlayVCD

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `488 (0x01E8)`
- Size bytes: `488`
- Parent: `CPulseCell_Outflow_PlayVCDBase`
- Inherited fields: `5`
- Product: Counter-Strike 2

## Inheritance

- [CPulseCell\_Outflow\_PlayVCDBase](/cs2/dumped_data/schema/server/CPulseCell_Outflow_PlayVCDBase) (class)
- [CPulseCell\_Outflow\_PlaySceneBase](/cs2/dumped_data/schema/server/CPulseCell_Outflow_PlaySceneBase) (class)
- [CPulseCell\_BaseYieldingInflow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseYieldingInflow) (class)
- [CPulseCell\_BaseFlow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseFlow) (class)
- [CPulseCell\_Base](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Base) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hChoreoScene` | [value.View](/cs2/api_reference/engine/value#valueview) | 312 (0x0138) | - | - | - |
| `m_OnPaused` | [CPulse\_OutflowConnection](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_OutflowConnection) | 320 (0x0140) | - | - | - |
| `m_OnResumed` | [CPulse\_OutflowConnection](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_OutflowConnection) | 392 (0x0188) | - | - | - |
| `m_OutRequirements` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CPulseCell\_Outflow\_PlayVCD.VCDRequirementInfo\_t](/cs2/dumped_data/schema/server/CPulseCell_Outflow_PlayVCD::VCDRequirementInfo_t)&gt; | 464 (0x01D0) | - | - | - |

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

## Inherited Fields From CPulseCell\_Outflow\_PlayVCDBase

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CPulseCell\_Outflow\_PlayVCD](/deadlock/dumped_data/schema/server/CPulseCell_Outflow_PlayVCD) | class | differs |


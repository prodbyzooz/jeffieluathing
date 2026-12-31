> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulse_OutflowConnection"
navbar: dynamic
asidebar: hide
---
# CPulse\_OutflowConnection

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_SourceOutflowName` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_nDestChunk` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nInstruction` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_OutflowRegisterMap` | [PulseRegisterMap\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseRegisterMap_t) | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseCell\_Outflow\_PlaySceneBase](/cs2/dumped_data/schema/server/CPulseCell_Outflow_PlaySceneBase) | `m_Triggers` | server | - |
| [CPulseCell\_Outflow\_PlayVCD](/cs2/dumped_data/schema/server/CPulseCell_Outflow_PlayVCD) | `m_OnPaused` | server | - |
| [CPulseCell\_Outflow\_PlayVCD](/cs2/dumped_data/schema/server/CPulseCell_Outflow_PlayVCD) | `m_OnResumed` | server | - |
| [CPulseCell\_Outflow\_PlayVCD.VCDRequirementInfo\_t](/cs2/dumped_data/schema/server/CPulseCell_Outflow_PlayVCD::VCDRequirementInfo_t) | `m_Outflow` | server | - |
| [CPulseCell\_Outflow\_ScriptedSequence](/cs2/dumped_data/schema/server/CPulseCell_Outflow_ScriptedSequence) | `m_Triggers` | server | - |
| [CPulse\_ResumePoint](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_ResumePoint) | - | pulse\_runtime\_lib | class |
| [CPulseCell\_BooleanSwitchState](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BooleanSwitchState) | `m_WhenTrue` | pulse\_runtime\_lib | - |
| [CPulseCell\_BooleanSwitchState](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BooleanSwitchState) | `m_WhenFalse` | pulse\_runtime\_lib | - |
| [CPulseCell\_FireCursors](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_FireCursors) | `m_Outflows` | pulse\_runtime\_lib | - |
| [CPulseCell\_InlineNodeSkipSelector](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_InlineNodeSkipSelector) | `m_FailOutflow` | pulse\_runtime\_lib | - |
| [CPulseCell\_Outflow\_CycleOrdered](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Outflow_CycleOrdered) | `m_Outputs` | pulse\_runtime\_lib | - |
| [CPulseCell\_Outflow\_CycleRandom](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Outflow_CycleRandom) | `m_Outputs` | pulse\_runtime\_lib | - |
| [CPulseCell\_Outflow\_CycleShuffled](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Outflow_CycleShuffled) | `m_Outputs` | pulse\_runtime\_lib | - |
| [CPulseCell\_RaceCursors](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_RaceCursors) | `m_Outflows` | pulse\_runtime\_lib | - |
| [CPulseCell\_Timeline.TimelineEvent\_t](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Timeline::TimelineEvent_t) | `m_EventOutflow` | pulse\_runtime\_lib | - |
| [OutflowWithRequirements\_t](/cs2/dumped_data/schema/pulse_runtime_lib/OutflowWithRequirements_t) | `m_Connection` | pulse\_runtime\_lib | - |
| [PulseNodeDynamicOutflows\_t.DynamicOutflow\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseNodeDynamicOutflows_t::DynamicOutflow_t) | `m_Connection` | pulse\_runtime\_lib | - |
| [SignatureOutflow\_Continue](/cs2/dumped_data/schema/pulse_runtime_lib/SignatureOutflow_Continue) | - | pulse\_runtime\_lib | class |
| [CPulseCell\_Outflow\_TestExplicitYesNo](/cs2/dumped_data/schema/pulse_system/CPulseCell_Outflow_TestExplicitYesNo) | `m_Yes` | pulse\_system | - |
| [CPulseCell\_Outflow\_TestExplicitYesNo](/cs2/dumped_data/schema/pulse_system/CPulseCell_Outflow_TestExplicitYesNo) | `m_No` | pulse\_system | - |
| [CPulseCell\_Outflow\_TestRandomYesNo](/cs2/dumped_data/schema/pulse_system/CPulseCell_Outflow_TestRandomYesNo) | `m_Yes` | pulse\_system | - |
| [CPulseCell\_Outflow\_TestRandomYesNo](/cs2/dumped_data/schema/pulse_system/CPulseCell_Outflow_TestRandomYesNo) | `m_No` | pulse\_system | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulse\_OutflowConnection](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulse_OutflowConnection) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulse_ResumePoint"
navbar: dynamic
asidebar: hide
---
# CPulse\_ResumePoint

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `CPulse_OutflowConnection`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [CPulse\_OutflowConnection](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_OutflowConnection) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

No fields.

## Inherited Fields From CPulse\_OutflowConnection

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_SourceOutflowName` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_nDestChunk` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nInstruction` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_OutflowRegisterMap` | [PulseRegisterMap\_t](/cs2/dumped_data/schema/pulse_runtime_lib/PulseRegisterMap_t) | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseCell\_PlaySequence](/cs2/dumped_data/schema/client/CPulseCell_PlaySequence) | `m_OnFinished` | client | - |
| [CPulseCell\_Outflow\_ListenForAnimgraphTag](/cs2/dumped_data/schema/server/CPulseCell_Outflow_ListenForAnimgraphTag) | `m_OnStart` | server | - |
| [CPulseCell\_Outflow\_ListenForAnimgraphTag](/cs2/dumped_data/schema/server/CPulseCell_Outflow_ListenForAnimgraphTag) | `m_OnEnd` | server | - |
| [CPulseCell\_Outflow\_PlaySceneBase](/cs2/dumped_data/schema/server/CPulseCell_Outflow_PlaySceneBase) | `m_OnFinished` | server | - |
| [CPulseCell\_Outflow\_PlayVOLine](/cs2/dumped_data/schema/server/CPulseCell_Outflow_PlayVOLine) | `m_OnFinished` | server | - |
| [CPulseCell\_Outflow\_ScriptedSequence](/cs2/dumped_data/schema/server/CPulseCell_Outflow_ScriptedSequence) | `m_OnFinished` | server | - |
| [CPulseCell\_PlaySequence](/cs2/dumped_data/schema/server/CPulseCell_PlaySequence) | `m_OnFinished` | server | - |
| [CPulseCell\_BaseLerp](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseLerp) | `m_WakeResume` | pulse\_runtime\_lib | - |
| [CPulseCell\_BaseYieldingInflow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseYieldingInflow) | `m_BaseFlow_OnAfterCancel` | pulse\_runtime\_lib | - |
| [CPulseCell\_BaseYieldingInflow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseYieldingInflow) | `m_BaseFlow_WhileActive` | pulse\_runtime\_lib | - |
| [CPulseCell\_FireCursors](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_FireCursors) | `m_OnFinished` | pulse\_runtime\_lib | - |
| [CPulseCell\_Inflow\_Wait](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Inflow_Wait) | `m_WakeResume` | pulse\_runtime\_lib | - |
| [CPulseCell\_Inflow\_Yield](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Inflow_Yield) | `m_UnyieldResume` | pulse\_runtime\_lib | - |
| [CPulseCell\_IntervalTimer](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_IntervalTimer) | `m_Completed` | pulse\_runtime\_lib | - |
| [CPulseCell\_RaceCursors](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_RaceCursors) | `m_OnFinished` | pulse\_runtime\_lib | - |
| [CPulseCell\_Step\_CallExternalMethod](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Step_CallExternalMethod) | `m_OnFinished` | pulse\_runtime\_lib | - |
| [CPulseCell\_Timeline](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Timeline) | `m_OnFinished` | pulse\_runtime\_lib | - |
| [CPulseCell\_WaitForCursorsWithTagBase](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_WaitForCursorsWithTagBase) | `m_WaitComplete` | pulse\_runtime\_lib | - |
| [CPulseCell\_WaitForObservable](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_WaitForObservable) | `m_OnTrue` | pulse\_runtime\_lib | - |
| [SignatureOutflow\_Resume](/cs2/dumped_data/schema/pulse_runtime_lib/SignatureOutflow_Resume) | - | pulse\_runtime\_lib | class |
| [CPulseCell\_TestWaitWithAutoTracepoints](/cs2/dumped_data/schema/pulse_system/CPulseCell_TestWaitWithAutoTracepoints) | `m_WakeResume` | pulse\_system | - |
| [CPulseCell\_TestWaitWithCursorState](/cs2/dumped_data/schema/pulse_system/CPulseCell_TestWaitWithCursorState) | `m_WakeResume` | pulse\_system | - |
| [CPulseCell\_TestWaitWithCursorState](/cs2/dumped_data/schema/pulse_system/CPulseCell_TestWaitWithCursorState) | `m_WakeFail` | pulse\_system | - |
| [CPulseCell\_TestYieldWithObservables](/cs2/dumped_data/schema/pulse_system/CPulseCell_TestYieldWithObservables) | `m_WakeResume` | pulse\_system | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulse\_ResumePoint](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulse_ResumePoint) | class | identical |


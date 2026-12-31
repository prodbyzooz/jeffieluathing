> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_BaseYieldingInflow"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_BaseYieldingInflow

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `216 (0xD8)`
- Size bytes: `216`
- Parent: `CPulseCell_BaseFlow`
- Inherited fields: `1`
- Product: Counter-Strike 2

### Metadata

- `MCustomFGDMetadata`: "\{ standard\_yielding\_flow = true \}"

## Inheritance

- [CPulseCell\_BaseFlow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseFlow) (class)
- [CPulseCell\_Base](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Base) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_BaseFlow_OnAfterCancel` | [CPulse\_ResumePoint](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_ResumePoint) | 72 (0x48) | - | - | `MPulseFGDSkipField` |
| `m_BaseFlow_WhileActive` | [CPulse\_ResumePoint](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_ResumePoint) | 144 (0x90) | - | - | `MPulseFGDSkipField` |

## Inherited Fields From CPulseCell\_Base

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nEditorNodeID` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MFgdFromSchemaCompletelySkipField` |

## Inherited Fields From CPulseCell\_BaseFlow

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseCell\_PlaySequence](/cs2/dumped_data/schema/client/CPulseCell_PlaySequence) | - | client | class |
| [CPulseCell\_ApplyAnimGraphParam](/cs2/dumped_data/schema/server/CPulseCell_ApplyAnimGraphParam) | - | server | class |
| [CPulseCell\_ApplyDynamicAttributeBase](/cs2/dumped_data/schema/server/CPulseCell_ApplyDynamicAttributeBase) | - | server | class |
| [CPulseCell\_ApplyEntityFlags](/cs2/dumped_data/schema/server/CPulseCell_ApplyEntityFlags) | - | server | class |
| [CPulseCell\_ApplyParent](/cs2/dumped_data/schema/server/CPulseCell_ApplyParent) | - | server | class |
| [CPulseCell\_Outflow\_ListenForAnimgraphTag](/cs2/dumped_data/schema/server/CPulseCell_Outflow_ListenForAnimgraphTag) | - | server | class |
| [CPulseCell\_Outflow\_ListenForEntityOutput](/cs2/dumped_data/schema/server/CPulseCell_Outflow_ListenForEntityOutput) | - | server | class |
| [CPulseCell\_Outflow\_PlaySceneBase](/cs2/dumped_data/schema/server/CPulseCell_Outflow_PlaySceneBase) | - | server | class |
| [CPulseCell\_Outflow\_PlayVOLine](/cs2/dumped_data/schema/server/CPulseCell_Outflow_PlayVOLine) | - | server | class |
| [CPulseCell\_Outflow\_ScriptedSequence](/cs2/dumped_data/schema/server/CPulseCell_Outflow_ScriptedSequence) | - | server | class |
| [CPulseCell\_PlaySequence](/cs2/dumped_data/schema/server/CPulseCell_PlaySequence) | - | server | class |
| [CPulseCell\_BaseLerp](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseLerp) | - | pulse\_runtime\_lib | class |
| [CPulseCell\_BaseState](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseState) | - | pulse\_runtime\_lib | class |
| [CPulseCell\_FireCursors](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_FireCursors) | - | pulse\_runtime\_lib | class |
| [CPulseCell\_Inflow\_Wait](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Inflow_Wait) | - | pulse\_runtime\_lib | class |
| [CPulseCell\_Inflow\_Yield](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Inflow_Yield) | - | pulse\_runtime\_lib | class |
| [CPulseCell\_IntervalTimer](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_IntervalTimer) | - | pulse\_runtime\_lib | class |
| [CPulseCell\_RaceCursors](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_RaceCursors) | - | pulse\_runtime\_lib | class |
| [CPulseCell\_Step\_CallExternalMethod](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Step_CallExternalMethod) | - | pulse\_runtime\_lib | class |
| [CPulseCell\_Timeline](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Timeline) | - | pulse\_runtime\_lib | class |
| [CPulseCell\_WaitForCursorsWithTagBase](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_WaitForCursorsWithTagBase) | - | pulse\_runtime\_lib | class |
| [CPulseCell\_WaitForObservable](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_WaitForObservable) | - | pulse\_runtime\_lib | class |
| [CPulseCell\_Test\_MultiOutflow\_WithParams\_Yielding](/cs2/dumped_data/schema/pulse_system/CPulseCell_Test_MultiOutflow_WithParams_Yielding) | - | pulse\_system | class |
| [CPulseCell\_TestWaitWithAutoTracepoints](/cs2/dumped_data/schema/pulse_system/CPulseCell_TestWaitWithAutoTracepoints) | - | pulse\_system | class |
| [CPulseCell\_TestWaitWithCursorState](/cs2/dumped_data/schema/pulse_system/CPulseCell_TestWaitWithCursorState) | - | pulse\_system | class |
| [CPulseCell\_TestYieldForever](/cs2/dumped_data/schema/pulse_system/CPulseCell_TestYieldForever) | - | pulse\_system | class |
| [CPulseCell\_TestYieldWithObservables](/cs2/dumped_data/schema/pulse_system/CPulseCell_TestYieldWithObservables) | - | pulse\_system | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulseCell\_BaseYieldingInflow](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseYieldingInflow) | class | differs |


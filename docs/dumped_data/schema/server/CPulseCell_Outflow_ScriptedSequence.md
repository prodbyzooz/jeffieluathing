> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_Outflow_ScriptedSequence"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_Outflow\_ScriptedSequence

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `408 (0x0198)`
- Size bytes: `408`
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
| `m_szSyncGroup` | [string](/cs2/api_reference/lua/base#string) | 216 (0xD8) | - | - | - |
| `m_nExpectedNumSequencesInSyncGroup` | [number](/cs2/api_reference/lua/base#number) | 224 (0xE0) | - | - | - |
| `m_bEnsureOnNavmeshOnFinish` | [boolean](/cs2/api_reference/lua/base#boolean) | 228 (0xE4) | - | - | - |
| `m_bDontTeleportAtEnd` | [boolean](/cs2/api_reference/lua/base#boolean) | 229 (0xE5) | - | - | - |
| `m_bDisallowInterrupts` | [boolean](/cs2/api_reference/lua/base#boolean) | 230 (0xE6) | - | - | - |
| `m_scriptedSequenceDataMain` | [PulseScriptedSequenceData\_t](/cs2/dumped_data/schema/server/PulseScriptedSequenceData_t) | 232 (0xE8) | - | - | - |
| `m_vecAdditionalActors` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[PulseScriptedSequenceData\_t](/cs2/dumped_data/schema/server/PulseScriptedSequenceData_t)&gt; | 288 (0x0120) | - | - | - |
| `m_OnFinished` | [CPulse\_ResumePoint](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_ResumePoint) | 312 (0x0138) | - | - | - |
| `m_Triggers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CPulse\_OutflowConnection](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_OutflowConnection)&gt; | 384 (0x0180) | - | - | - |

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
| Deadlock | server | [CPulseCell\_Outflow\_ScriptedSequence](/deadlock/dumped_data/schema/server/CPulseCell_Outflow_ScriptedSequence) | class | differs |


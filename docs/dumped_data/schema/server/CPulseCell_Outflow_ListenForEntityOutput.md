> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_Outflow_ListenForEntityOutput"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_Outflow\_ListenForEntityOutput

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `304 (0x0130)`
- Size bytes: `304`
- Parent: `CPulseCell_BaseYieldingInflow`
- Inherited fields: `3`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Wait for Entity Output"
- `MPropertyDescription`: "Waits for the entity to fire a specific output. By default, this listens once, but can be configured to listen until canceled."
- `MPulseEditorSubHeaderText`: "\{ 'Output'='m\_strEntityOutput' 'Until Canceled'='m\_bListenUntilCanceled' \}"
- `MPulseEditorHeaderIcon`: "tools/images/pulse\_editor/inflow\_wait.png"

## Inheritance

- [CPulseCell\_BaseYieldingInflow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseYieldingInflow) (class)
- [CPulseCell\_BaseFlow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseFlow) (class)
- [CPulseCell\_Base](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Base) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_OnFired` | [SignatureOutflow\_Resume](/cs2/dumped_data/schema/pulse_runtime_lib/SignatureOutflow_Resume) | 216 (0xD8) | - | - | - |
| `m_strEntityOutput` | [string](/cs2/api_reference/lua/base#string) | 288 (0x0120) | - | - | - |
| `m_bListenUntilCanceled` | [boolean](/cs2/api_reference/lua/base#boolean) | 296 (0x0128) | - | - | `MPropertyDescription`: "Continue listening for the output until canceled." |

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
| Deadlock | server | [CPulseCell\_Outflow\_ListenForEntityOutput](/deadlock/dumped_data/schema/server/CPulseCell_Outflow_ListenForEntityOutput) | class | differs |


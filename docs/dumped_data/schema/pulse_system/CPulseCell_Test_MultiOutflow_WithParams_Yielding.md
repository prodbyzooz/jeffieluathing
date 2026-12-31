> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_Test_MultiOutflow_WithParams_Yielding"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_Test\_MultiOutflow\_WithParams\_Yielding

Schema class in module `pulse_system`.

## Summary

- Kind: `class`
- Module: `pulse_system`
- Size: `576 (0x0240)`
- Size bytes: `576`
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
| `m_Out1` | [SignatureOutflow\_Continue](/cs2/dumped_data/schema/pulse_runtime_lib/SignatureOutflow_Continue) | 216 (0xD8) | - | - | - |
| `m_AsyncChild1` | [SignatureOutflow\_Continue](/cs2/dumped_data/schema/pulse_runtime_lib/SignatureOutflow_Continue) | 288 (0x0120) | - | - | - |
| `m_AsyncChild2` | [SignatureOutflow\_Continue](/cs2/dumped_data/schema/pulse_runtime_lib/SignatureOutflow_Continue) | 360 (0x0168) | - | - | - |
| `m_YieldResume1` | [SignatureOutflow\_Resume](/cs2/dumped_data/schema/pulse_runtime_lib/SignatureOutflow_Resume) | 432 (0x01B0) | - | - | - |
| `m_YieldResume2` | [SignatureOutflow\_Resume](/cs2/dumped_data/schema/pulse_runtime_lib/SignatureOutflow_Resume) | 504 (0x01F8) | - | - | - |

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
| Deadlock | pulse\_system | [CPulseCell\_Test\_MultiOutflow\_WithParams\_Yielding](/deadlock/dumped_data/schema/pulse_system/CPulseCell_Test_MultiOutflow_WithParams_Yielding) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_LerpCameraSettings"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_LerpCameraSettings

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `328 (0x0148)`
- Size bytes: `328`
- Parent: `CPulseCell_BaseLerp`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [CPulseCell\_BaseLerp](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseLerp) (class)
- [CPulseCell\_BaseYieldingInflow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseYieldingInflow) (class)
- [CPulseCell\_BaseFlow](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseFlow) (class)
- [CPulseCell\_Base](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Base) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flSeconds` | [number](/cs2/api_reference/lua/base#number) | 288 (0x0120) | - | - | - |
| `m_Start` | [PointCameraSettings\_t](/cs2/dumped_data/schema/server/PointCameraSettings_t) | 292 (0x0124) | - | - | - |
| `m_End` | [PointCameraSettings\_t](/cs2/dumped_data/schema/server/PointCameraSettings_t) | 308 (0x0134) | - | - | - |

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

## Inherited Fields From CPulseCell\_BaseLerp

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_WakeResume` | [CPulse\_ResumePoint](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_ResumePoint) | 216 (0xD8) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CPulseCell\_LerpCameraSettings](/cs2/dumped_data/schema/client/CPulseCell_LerpCameraSettings) | class | - |
| Deadlock | server | [CPulseCell\_LerpCameraSettings](/deadlock/dumped_data/schema/server/CPulseCell_LerpCameraSettings) | class | differs |


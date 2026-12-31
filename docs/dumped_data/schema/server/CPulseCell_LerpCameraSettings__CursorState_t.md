> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseCell_LerpCameraSettings::CursorState_t"
navbar: dynamic
asidebar: hide
---
# CPulseCell\_LerpCameraSettings::CursorState\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `44 (0x2C)`
- Size bytes: `44`
- Parent: `CPulseCell_BaseLerp.CursorState_t`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CPulseCell\_BaseLerp.CursorState\_t](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_BaseLerp::CursorState_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hCamera` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | - |
| `m_OverlaidStart` | [PointCameraSettings\_t](/cs2/dumped_data/schema/server/PointCameraSettings_t) | 12 (0x0C) | - | - | - |
| `m_OverlaidEnd` | [PointCameraSettings\_t](/cs2/dumped_data/schema/server/PointCameraSettings_t) | 28 (0x1C) | - | - | - |

## Inherited Fields From CPulseCell\_BaseLerp.CursorState\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_StartTime` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_EndTime` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CPulseCell\_LerpCameraSettings::CursorState\_t](/cs2/dumped_data/schema/client/CPulseCell_LerpCameraSettings::CursorState_t) | class | - |
| Deadlock | server | [CPulseCell\_LerpCameraSettings::CursorState\_t](/deadlock/dumped_data/schema/server/CPulseCell_LerpCameraSettings::CursorState_t) | class | differs |


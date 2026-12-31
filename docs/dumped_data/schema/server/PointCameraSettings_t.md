> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PointCameraSettings_t"
navbar: dynamic
asidebar: hide
---
# PointCameraSettings\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flNearBlurryDistance` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flNearCrispDistance` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flFarCrispDistance` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flFarBlurryDistance` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseCell\_LerpCameraSettings](/cs2/dumped_data/schema/client/CPulseCell_LerpCameraSettings) | `m_Start` | client | - |
| [CPulseCell\_LerpCameraSettings](/cs2/dumped_data/schema/client/CPulseCell_LerpCameraSettings) | `m_End` | client | - |
| [CPulseCell\_LerpCameraSettings.CursorState\_t](/cs2/dumped_data/schema/client/CPulseCell_LerpCameraSettings::CursorState_t) | `m_OverlaidStart` | client | - |
| [CPulseCell\_LerpCameraSettings.CursorState\_t](/cs2/dumped_data/schema/client/CPulseCell_LerpCameraSettings::CursorState_t) | `m_OverlaidEnd` | client | - |
| [CPulseCell\_LerpCameraSettings](/cs2/dumped_data/schema/server/CPulseCell_LerpCameraSettings) | `m_Start` | server | - |
| [CPulseCell\_LerpCameraSettings](/cs2/dumped_data/schema/server/CPulseCell_LerpCameraSettings) | `m_End` | server | - |
| [CPulseCell\_LerpCameraSettings.CursorState\_t](/cs2/dumped_data/schema/server/CPulseCell_LerpCameraSettings::CursorState_t) | `m_OverlaidStart` | server | - |
| [CPulseCell\_LerpCameraSettings.CursorState\_t](/cs2/dumped_data/schema/server/CPulseCell_LerpCameraSettings::CursorState_t) | `m_OverlaidEnd` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [PointCameraSettings\_t](/deadlock/dumped_data/schema/server/PointCameraSettings_t) | class | differs |


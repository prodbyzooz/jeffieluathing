> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NmSyncTrackTime_t"
navbar: dynamic
asidebar: hide
---
# NmSyncTrackTime\_t

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `8 (0x08)`
- Size bytes: `8`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nEventIdx` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_percentageThrough` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 4 (0x04) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [NmSyncTrackTimeRange\_t](/cs2/dumped_data/schema/animlib/NmSyncTrackTimeRange_t) | `m_startTime` | animlib | - |
| [NmSyncTrackTimeRange\_t](/cs2/dumped_data/schema/animlib/NmSyncTrackTimeRange_t) | `m_endTime` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [NmSyncTrackTime\_t](/deadlock/dumped_data/schema/animlib/NmSyncTrackTime_t) | class | differs |


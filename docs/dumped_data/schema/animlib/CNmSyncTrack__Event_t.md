> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmSyncTrack::Event_t"
navbar: dynamic
asidebar: hide
---
# CNmSyncTrack::Event\_t

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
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
| `m_ID` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_startTime` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 8 (0x08) | - | - | - |
| `m_duration` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 12 (0x0C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmSyncTrack](/cs2/dumped_data/schema/animlib/CNmSyncTrack) | `m_syncEvents` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmSyncTrack::Event\_t](/deadlock/dumped_data/schema/animlib/CNmSyncTrack::Event_t) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NmPercent_t"
navbar: dynamic
asidebar: hide
---
# NmPercent\_t

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flValue` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmEvent](/cs2/dumped_data/schema/animlib/CNmEvent) | `m_flStartTime` | animlib | - |
| [CNmEvent](/cs2/dumped_data/schema/animlib/CNmEvent) | `m_flDuration` | animlib | - |
| [CNmSyncTrack.Event\_t](/cs2/dumped_data/schema/animlib/CNmSyncTrack::Event_t) | `m_startTime` | animlib | - |
| [CNmSyncTrack.Event\_t](/cs2/dumped_data/schema/animlib/CNmSyncTrack::Event_t) | `m_duration` | animlib | - |
| [CNmSyncTrack.EventMarker\_t](/cs2/dumped_data/schema/animlib/CNmSyncTrack::EventMarker_t) | `m_startTime` | animlib | - |
| [CNmTransitionNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmTransitionNode::CDefinition) | `m_boneMaskBlendInTimePercentage` | animlib | - |
| [NmSyncTrackTime\_t](/cs2/dumped_data/schema/animlib/NmSyncTrackTime_t) | `m_percentageThrough` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [NmPercent\_t](/deadlock/dumped_data/schema/animlib/NmPercent_t) | class | differs |


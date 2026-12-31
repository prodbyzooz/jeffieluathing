> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmSyncTrack"
navbar: dynamic
asidebar: hide
---
# CNmSyncTrack

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `176 (0xB0)`
- Size bytes: `176`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_syncEvents` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CNmSyncTrack.Event\_t](/cs2/dumped_data/schema/animlib/CNmSyncTrack::Event_t)&gt; | 0 (0x00) | - | - | - |
| `m_nStartEventOffset` | [number](/cs2/api_reference/lua/base#number) | 168 (0xA8) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmClip](/cs2/dumped_data/schema/animlib/CNmClip) | `m_syncTrack` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmSyncTrack](/deadlock/dumped_data/schema/animlib/CNmSyncTrack) | class | differs |


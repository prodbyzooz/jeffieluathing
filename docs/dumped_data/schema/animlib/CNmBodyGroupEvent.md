> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmBodyGroupEvent"
navbar: dynamic
asidebar: hide
---
# CNmBodyGroupEvent

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `CNmEvent`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CNmEvent](/cs2/dumped_data/schema/animlib/CNmEvent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_target` | [CNmEventTargetEntity\_t](/cs2/dumped_data/schema/animlib/CNmEventTargetEntity_t) | 24 (0x18) | - | - | - |
| `m_groupName` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `m_choiceName` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | - |

## Inherited Fields From CNmEvent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flStartTime` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 8 (0x08) | - | - | - |
| `m_flDuration` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 12 (0x0C) | - | - | - |
| `m_syncID` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmBodyGroupNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmBodyGroupNode::CDefinition) | `m_event` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmBodyGroupEvent](/deadlock/dumped_data/schema/animlib/CNmBodyGroupEvent) | class | differs |


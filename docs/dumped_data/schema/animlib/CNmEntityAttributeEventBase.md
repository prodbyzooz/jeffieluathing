> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmEntityAttributeEventBase"
navbar: dynamic
asidebar: hide
---
# CNmEntityAttributeEventBase

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `56 (0x38)`
- Size bytes: `56`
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
| `m_attributeName` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |

## Inherited Fields From CNmEvent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flStartTime` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 8 (0x08) | - | - | - |
| `m_flDuration` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 12 (0x0C) | - | - | - |
| `m_syncID` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmEntityAttributeFloatEvent](/cs2/dumped_data/schema/animlib/CNmEntityAttributeFloatEvent) | - | animlib | class |
| [CNmEntityAttributeIntEvent](/cs2/dumped_data/schema/animlib/CNmEntityAttributeIntEvent) | - | animlib | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmEntityAttributeEventBase](/deadlock/dumped_data/schema/animlib/CNmEntityAttributeEventBase) | class | differs |


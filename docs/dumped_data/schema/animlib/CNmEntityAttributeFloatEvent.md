> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmEntityAttributeFloatEvent"
navbar: dynamic
asidebar: hide
---
# CNmEntityAttributeFloatEvent

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `120 (0x78)`
- Size bytes: `120`
- Parent: `CNmEntityAttributeEventBase`
- Inherited fields: `5`
- Product: Counter-Strike 2

## Inheritance

- [CNmEntityAttributeEventBase](/cs2/dumped_data/schema/animlib/CNmEntityAttributeEventBase) (class)
- [CNmEvent](/cs2/dumped_data/schema/animlib/CNmEvent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_FloatValue` | [value.View](/cs2/api_reference/engine/value#valueview) | 56 (0x38) | - | - | - |

## Inherited Fields From CNmEvent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flStartTime` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 8 (0x08) | - | - | - |
| `m_flDuration` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 12 (0x0C) | - | - | - |
| `m_syncID` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |

## Inherited Fields From CNmEntityAttributeEventBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_target` | [CNmEventTargetEntity\_t](/cs2/dumped_data/schema/animlib/CNmEventTargetEntity_t) | 24 (0x18) | - | - | - |
| `m_attributeName` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmEntityAttributeFloatEvent](/deadlock/dumped_data/schema/animlib/CNmEntityAttributeFloatEvent) | class | differs |


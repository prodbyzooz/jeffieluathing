> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmClothEvent"
navbar: dynamic
asidebar: hide
---
# CNmClothEvent

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `CNmEvent`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CNmEvent](/cs2/dumped_data/schema/animlib/CNmEvent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_type` | [CNmClothEvent.Type\_t](/cs2/dumped_data/schema/animlib/CNmClothEvent::Type_t) | 24 (0x18) | - | - | - |
| `m_flStiffness` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_flSpeedIn` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_flSpeedOut` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_flLengthSeconds` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_vertexSetName` | [string](/cs2/api_reference/lua/base#string) | 48 (0x30) | - | - | - |
| `m_effectName` | [string](/cs2/api_reference/lua/base#string) | 56 (0x38) | - | - | - |

## Inherited Fields From CNmEvent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flStartTime` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 8 (0x08) | - | - | - |
| `m_flDuration` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 12 (0x0C) | - | - | - |
| `m_syncID` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmClothEvent](/deadlock/dumped_data/schema/animlib/CNmClothEvent) | class | differs |


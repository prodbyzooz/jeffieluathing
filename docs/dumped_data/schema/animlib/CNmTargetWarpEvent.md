> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmTargetWarpEvent"
navbar: dynamic
asidebar: hide
---
# CNmTargetWarpEvent

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `CNmEvent`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CNmEvent](/cs2/dumped_data/schema/animlib/CNmEvent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_rule` | [NmTargetWarpRule\_t](/cs2/dumped_data/schema/animlib/NmTargetWarpRule_t) | 24 (0x18) | - | - | - |
| `m_algorithm` | [NmTargetWarpAlgorithm\_t](/cs2/dumped_data/schema/animlib/NmTargetWarpAlgorithm_t) | 25 (0x19) | - | - | - |

## Inherited Fields From CNmEvent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flStartTime` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 8 (0x08) | - | - | - |
| `m_flDuration` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 12 (0x0C) | - | - | - |
| `m_syncID` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmTargetWarpEvent](/deadlock/dumped_data/schema/animlib/CNmTargetWarpEvent) | class | differs |


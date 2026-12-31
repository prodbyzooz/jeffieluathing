> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmLegacyEvent"
navbar: dynamic
asidebar: hide
---
# CNmLegacyEvent

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `CNmEvent`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CNmEvent](/cs2/dumped_data/schema/animlib/CNmEvent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_animEventClassName` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `m_KV` | [value.View](/cs2/api_reference/engine/value#valueview) | 32 (0x20) | - | - | - |

## Inherited Fields From CNmEvent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flStartTime` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 8 (0x08) | - | - | - |
| `m_flDuration` | [NmPercent\_t](/cs2/dumped_data/schema/animlib/NmPercent_t) | 12 (0x0C) | - | - | - |
| `m_syncID` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmLegacyEvent](/deadlock/dumped_data/schema/animlib/CNmLegacyEvent) | class | differs |


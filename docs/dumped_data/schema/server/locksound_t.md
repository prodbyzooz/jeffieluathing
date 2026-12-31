> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "locksound_t"
navbar: dynamic
asidebar: hide
---
# locksound\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `sLockedSound` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | - |
| `sUnlockedSound` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | - |
| `flwaitSound` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseButton](/cs2/dumped_data/schema/server/CBaseButton) | `m_ls` | server | - |
| [CBaseDoor](/cs2/dumped_data/schema/server/CBaseDoor) | `m_ls` | server | - |
| [CBasePropDoor](/cs2/dumped_data/schema/server/CBasePropDoor) | `m_ls` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [locksound\_t](/deadlock/dumped_data/schema/server/locksound_t) | class | differs |


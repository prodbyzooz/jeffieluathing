> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SPAWNGROUP_HEADER"
navbar: dynamic
asidebar: hide
---
# SPAWNGROUP\_HEADER

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sGroupName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_sEntityLumpName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_vecWorldOffset` | [matrix3x4a\_t](/cs2/api_reference/mathlib/matrix3x4#matrix3x4a_t) | 16 (0x10) | - | - | - |
| `m_bClientSpawnGroup` | [boolean](/cs2/api_reference/lua/base#boolean) | 64 (0x40) | - | - | - |
| `m_bSuppressAllEntities` | [boolean](/cs2/api_reference/lua/base#boolean) | 65 (0x41) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [SPAWNGROUP\_HEADER](/deadlock/dumped_data/schema/server/SPAWNGROUP_HEADER) | class | differs |


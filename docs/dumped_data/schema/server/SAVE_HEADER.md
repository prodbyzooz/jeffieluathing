> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SAVE_HEADER"
navbar: dynamic
asidebar: hide
---
# SAVE\_HEADER

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_saveId` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_version` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_nConnectionCount` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_nMapVersion` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_sSpawnGroupName` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_vecWorldOffset` | [matrix3x4a\_t](/cs2/api_reference/mathlib/matrix3x4#matrix3x4a_t) | 32 (0x20) | - | - | - |
| `m_flSaveTime` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [SAVE\_HEADER](/deadlock/dumped_data/schema/server/SAVE_HEADER) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "levellist_t"
navbar: dynamic
asidebar: hide
---
# levellist\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sMapName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_sLandmarkName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_hEntLandmark` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 16 (0x10) | - | - | - |
| `m_vecLandmarkOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 20 (0x14) | - | - | - |
| `m_vecLandmarkAngles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 32 (0x20) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [levellist\_t](/deadlock/dumped_data/schema/server/levellist_t) | class | differs |


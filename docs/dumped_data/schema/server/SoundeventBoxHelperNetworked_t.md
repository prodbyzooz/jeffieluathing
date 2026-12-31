> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SoundeventBoxHelperNetworked_t"
navbar: dynamic
asidebar: hide
---
# SoundeventBoxHelperNetworked\_t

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
| `vOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `qAngles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 12 (0x0C) | - | - | - |
| `vMins` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 24 (0x18) | - | - | - |
| `vMaxs` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 36 (0x24) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_SoundEventBoxEntity](/cs2/dumped_data/schema/client/C_SoundEventBoxEntity) | `m_vecBoxHelpersNetworked` | client | - |
| [CSoundEventBoxEntity](/cs2/dumped_data/schema/server/CSoundEventBoxEntity) | `m_vecBoxHelpersNetworked` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [SoundeventBoxHelperNetworked\_t](/deadlock/dumped_data/schema/server/SoundeventBoxHelperNetworked_t) | class | differs |


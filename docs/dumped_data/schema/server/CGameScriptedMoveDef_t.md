> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CGameScriptedMoveDef_t"
navbar: dynamic
asidebar: hide
---
# CGameScriptedMoveDef\_t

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
| `m_vDestOffset` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `m_hDestEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 12 (0x0C) | - | - | - |
| `m_angDest` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 16 (0x10) | - | - | - |
| `m_flDuration` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_flAngRate` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_flMoveSpeed` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_bAimDisabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 40 (0x28) | - | - | - |
| `m_bIgnoreRotation` | [boolean](/cs2/api_reference/lua/base#boolean) | 41 (0x29) | - | - | - |
| `m_nForcedCrouchState` | [ForcedCrouchState\_t](/cs2/dumped_data/schema/server/ForcedCrouchState_t) | 44 (0x2C) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CGameScriptedMoveDef\_t](/deadlock/dumped_data/schema/server/CGameScriptedMoveDef_t) | class | differs |


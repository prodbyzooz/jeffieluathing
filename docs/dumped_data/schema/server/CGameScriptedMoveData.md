> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CGameScriptedMoveData"
navbar: dynamic
asidebar: hide
---
# CGameScriptedMoveData

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `116 (0x74)`
- Size bytes: `116`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vAccumulatedRootMotion` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `m_angAccumulatedRootMotionRotation` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 12 (0x0C) | - | - | - |
| `m_vSrc` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 24 (0x18) | - | - | - |
| `m_angSrc` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 36 (0x24) | - | - | - |
| `m_angCurrent` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 48 (0x30) | - | - | - |
| `m_flLockedSpeed` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |
| `m_flAngRate` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_flDuration` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |
| `m_flStartTime` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_bActive` | [boolean](/cs2/api_reference/lua/base#boolean) | 76 (0x4C) | - | - | - |
| `m_bTeleportOnEnd` | [boolean](/cs2/api_reference/lua/base#boolean) | 77 (0x4D) | - | - | - |
| `m_bIgnoreRotation` | [boolean](/cs2/api_reference/lua/base#boolean) | 78 (0x4E) | - | - | - |
| `m_bSuccess` | [boolean](/cs2/api_reference/lua/base#boolean) | 79 (0x4F) | - | - | - |
| `m_nForcedCrouchState` | [ForcedCrouchState\_t](/cs2/dumped_data/schema/server/ForcedCrouchState_t) | 80 (0x50) | - | - | - |
| `m_bIgnoreCollisions` | [boolean](/cs2/api_reference/lua/base#boolean) | 84 (0x54) | - | - | - |
| `m_vDest` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 88 (0x58) | - | - | - |
| `m_angDst` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 100 (0x64) | - | - | - |
| `m_hDestEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 112 (0x70) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CGameScriptedMoveData](/deadlock/dumped_data/schema/server/CGameScriptedMoveData) | class | differs |


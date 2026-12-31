> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CEffectData"
navbar: dynamic
asidebar: hide
---
# CEffectData

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `112 (0x70)`
- Size bytes: `112`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 8 (0x08) | - | - | - |
| `m_vStart` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 20 (0x14) | - | - | - |
| `m_vNormal` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 32 (0x20) | - | - | - |
| `m_vAngles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 44 (0x2C) | - | - | - |
| `m_hEntity` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 56 (0x38) | - | - | - |
| `m_hOtherEntity` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 60 (0x3C) | - | - | - |
| `m_flScale` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_flMagnitude` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |
| `m_flRadius` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_nSurfaceProp` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 76 (0x4C) | - | - | - |
| `m_nEffectIndex` | [value.View](/cs2/api_reference/engine/value#valueview) | 80 (0x50) | - | - | - |
| `m_nDamageType` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |
| `m_nPenetrate` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | - |
| `m_nMaterial` | [number](/cs2/api_reference/lua/base#number) | 94 (0x5E) | - | - | - |
| `m_nHitBox` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |
| `m_nColor` | [number](/cs2/api_reference/lua/base#number) | 98 (0x62) | - | - | - |
| `m_fFlags` | [number](/cs2/api_reference/lua/base#number) | 99 (0x63) | - | - | - |
| `m_nAttachmentIndex` | [number](/cs2/api_reference/lua/base#number) | 100 (0x64) | - | - | - |
| `m_nAttachmentName` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 104 (0x68) | - | - | - |
| `m_iEffectName` | [number](/cs2/api_reference/lua/base#number) | 108 (0x6C) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CEffectData](/cs2/dumped_data/schema/client/CEffectData) | class | - |
| Deadlock | server | [CEffectData](/deadlock/dumped_data/schema/server/CEffectData) | class | differs |


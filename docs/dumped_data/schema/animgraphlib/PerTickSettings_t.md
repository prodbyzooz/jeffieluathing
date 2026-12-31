> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PerTickSettings_t"
navbar: dynamic
asidebar: hide
---
# PerTickSettings\_t

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `1728 (0x06C0)`
- Size bytes: `1728`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_startingLocalToWorld` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 0 (0x00) | - | - | - |
| `m_prevLocalToWorld` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 32 (0x20) | - | - | - |
| `m_finalLocalToWorld` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 64 (0x40) | - | - | - |
| `m_rootMotion` | [CRootMotion](/cs2/dumped_data/schema/animgraphlib/CRootMotion) | 96 (0x60) | - | - | - |
| `m_updateID` | [number](/cs2/api_reference/lua/base#number) | 1692 (0x069C) | - | - | - |
| `m_flLastTimeStep` | [number](/cs2/api_reference/lua/base#number) | 1700 (0x06A4) | - | - | - |
| `m_flPrevAnimTime` | [number](/cs2/api_reference/lua/base#number) | 1704 (0x06A8) | - | - | - |
| `m_flNextAnimTime` | [number](/cs2/api_reference/lua/base#number) | 1708 (0x06AC) | - | - | - |
| `m_bAwaken` | [boolean](/cs2/api_reference/lua/base#boolean) | 1716 (0x06B4) | - | - | - |
| `m_bTeleported` | [boolean](/cs2/api_reference/lua/base#boolean) | 1717 (0x06B5) | - | - | - |
| `m_bIsClient` | [boolean](/cs2/api_reference/lua/base#boolean) | 1718 (0x06B6) | - | - | - |
| `m_bIsPredicted` | [boolean](/cs2/api_reference/lua/base#boolean) | 1719 (0x06B7) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [PerTickSettings\_t](/deadlock/dumped_data/schema/animgraphlib/PerTickSettings_t) | class | differs |


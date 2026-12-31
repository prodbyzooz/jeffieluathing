> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CEnvWindShared"
navbar: dynamic
asidebar: hide
---
# CEnvWindShared

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `304 (0x0130)`
- Size bytes: `304`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flStartTime` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MNotSaved` |
| `m_iWindSeed` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MNotSaved` |
| `m_iMinWind` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_iMaxWind` | [number](/cs2/api_reference/lua/base#number) | 18 (0x12) | - | - | - |
| `m_windRadius` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_iMinGust` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_iMaxGust` | [number](/cs2/api_reference/lua/base#number) | 26 (0x1A) | - | - | - |
| `m_flMinGustDelay` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_flMaxGustDelay` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_flGustDuration` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_iGustDirChange` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_iInitialWindDir` | [number](/cs2/api_reference/lua/base#number) | 42 (0x2A) | - | - | `MNotSaved` |
| `m_flInitialWindSpeed` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | `MNotSaved` |
| `m_location` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 48 (0x30) | - | - | `MNotSaved` |
| `m_OnGustStart` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 64 (0x40) | - | - | - |
| `m_OnGustEnd` | [CEntityIOOutput](/cs2/dumped_data/schema/entity2/CEntityIOOutput) | 88 (0x58) | - | - | - |
| `m_hEntOwner` | [value.View](/cs2/api_reference/engine/value#valueview) | 112 (0x70) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CEnvWind](/cs2/dumped_data/schema/server/CEnvWind) | `m_EnvWindShared` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [C\_EnvWindShared](/cs2/dumped_data/schema/client/C_EnvWindShared) | class | - |
| Deadlock | server | [CEnvWindShared](/deadlock/dumped_data/schema/server/CEnvWindShared) | class | differs |


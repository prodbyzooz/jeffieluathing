> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_fogplayerparams_t"
navbar: dynamic
asidebar: hide
---
# C\_fogplayerparams\_t

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hCtrl` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 8 (0x08) | - | - | - |
| `m_flTransitionTime` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_OldColor` | [Color](/cs2/api_reference/mathlib/color#color-1) | 16 (0x10) | - | - | - |
| `m_flOldStart` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_flOldEnd` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_flOldMaxDensity` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | `MNotSaved` |
| `m_flOldHDRColorScale` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | `MNotSaved` |
| `m_flOldFarZ` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | `MNotSaved` |
| `m_NewColor` | [Color](/cs2/api_reference/mathlib/color#color-1) | 40 (0x28) | - | - | - |
| `m_flNewStart` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_flNewEnd` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_flNewMaxDensity` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | `MNotSaved` |
| `m_flNewHDRColorScale` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | `MNotSaved` |
| `m_flNewFarZ` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPlayer\_CameraServices](/cs2/dumped_data/schema/client/CPlayer_CameraServices) | `m_PlayerFog` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | client | [C\_fogplayerparams\_t](/deadlock/dumped_data/schema/client/C_fogplayerparams_t) | class | differs |


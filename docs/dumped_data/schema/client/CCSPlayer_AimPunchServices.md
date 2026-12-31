> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayer_AimPunchServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayer\_AimPunchServices

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `232 (0xE8)`
- Size bytes: `232`
- Parent: `CPlayerPawnComponent`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_predictableBaseTick` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_predictableBaseTickInterpAmount` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |
| `m_predictableBaseAngle` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 80 (0x50) | - | - | - |
| `m_predictableBaseAngleVel` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 92 (0x5C) | - | - | - |
| `m_unpredictableBaseTick` | [number](/cs2/api_reference/lua/base#number) | 160 (0xA0) | - | - | - |
| `m_unpredictableBaseAngle` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 164 (0xA4) | - | - | - |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_CSPlayerPawn](/cs2/dumped_data/schema/client/C_CSPlayerPawn) | `m_pAimPunchServices` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CCSPlayer\_AimPunchServices](/cs2/dumped_data/schema/server/CCSPlayer_AimPunchServices) | class | - |


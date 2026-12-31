> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayer_WaterServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayer\_WaterServices

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `128 (0x80)`
- Size bytes: `128`
- Parent: `CPlayer_WaterServices`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CPlayer\_WaterServices](/cs2/dumped_data/schema/server/CPlayer_WaterServices) (class)
- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_NextDrownDamageTime` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_nDrownDmgRate` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |
| `m_AirFinishedTime` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_flWaterJumpTime` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |
| `m_vecWaterJumpVel` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 88 (0x58) | - | - | - |
| `m_flSwimSoundTime` | [number](/cs2/api_reference/lua/base#number) | 100 (0x64) | - | - | - |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Inherited Fields From CPlayer\_WaterServices

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CCSPlayer\_WaterServices](/cs2/dumped_data/schema/client/CCSPlayer_WaterServices) | class | - |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "sky3dparams_t"
navbar: dynamic
asidebar: hide
---
# sky3dparams\_t

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `144 (0x90)`
- Size bytes: `144`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `scale` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `origin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 12 (0x0C) | - | - | - |
| `bClip3DSkyBoxNearToWorldFar` | [boolean](/cs2/api_reference/lua/base#boolean) | 24 (0x18) | - | - | `MNotSaved` |
| `flClip3DSkyBoxNearToWorldFarOffset` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | `MNotSaved` |
| `fog` | [fogparams\_t](/cs2/dumped_data/schema/client/fogparams_t) | 32 (0x20) | - | - | `MNotSaved` |
| `m_nWorldGroupID` | [value.View](/cs2/api_reference/engine/value#valueview) | 136 (0x88) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BasePlayerPawn](/cs2/dumped_data/schema/client/C_BasePlayerPawn) | `m_skybox3d` | client | - |
| [C\_SkyCamera](/cs2/dumped_data/schema/client/C_SkyCamera) | `m_skyboxData` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [sky3dparams\_t](/cs2/dumped_data/schema/server/sky3dparams_t) | class | - |
| Deadlock | client | [sky3dparams\_t](/deadlock/dumped_data/schema/client/sky3dparams_t) | class | differs |


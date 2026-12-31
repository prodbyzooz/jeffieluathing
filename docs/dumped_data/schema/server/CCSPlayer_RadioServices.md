> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayer_RadioServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayer\_RadioServices

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `104 (0x68)`
- Size bytes: `104`
- Parent: `CPlayerPawnComponent`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flGotHostageTalkTimer` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_flDefusingTalkTimer` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |
| `m_flC4PlantTalkTimer` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_flRadioTokenSlots` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 3&gt; | 84 (0x54) | - | - | - |
| `m_bIgnoreRadio` | [boolean](/cs2/api_reference/lua/base#boolean) | 96 (0x60) | - | - | - |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayerPawn](/cs2/dumped_data/schema/server/CCSPlayerPawn) | `m_pRadioServices` | server | - |


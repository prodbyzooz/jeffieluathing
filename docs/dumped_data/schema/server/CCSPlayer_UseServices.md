> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayer_UseServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayer\_UseServices

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `88 (0x58)`
- Size bytes: `88`
- Parent: `CPlayer_UseServices`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CPlayer\_UseServices](/cs2/dumped_data/schema/server/CPlayer_UseServices) (class)
- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hLastKnownUseEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 72 (0x48) | - | - | - |
| `m_flLastUseTimeStamp` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |
| `m_flTimeLastUsedWindow` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Inherited Fields From CPlayer\_UseServices

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CCSPlayer\_UseServices](/cs2/dumped_data/schema/client/CCSPlayer_UseServices) | class | - |


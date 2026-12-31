> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayerController_DamageServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayerController\_DamageServices

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `208 (0xD0)`
- Size bytes: `208`
- Parent: `CPlayerControllerComponent`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerControllerComponent](/cs2/dumped_data/schema/server/CPlayerControllerComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nSendUpdate` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_DamageList` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CDamageRecord](/cs2/dumped_data/schema/server/CDamageRecord)&gt; | 72 (0x48) | - | - | - |

## Inherited Fields From CPlayerControllerComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayerController](/cs2/dumped_data/schema/server/CCSPlayerController) | `m_pDamageServices` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CCSPlayerController\_DamageServices](/cs2/dumped_data/schema/client/CCSPlayerController_DamageServices) | class | - |


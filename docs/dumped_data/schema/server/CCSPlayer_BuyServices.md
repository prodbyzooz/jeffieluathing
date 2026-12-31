> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayer_BuyServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayer\_BuyServices

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `344 (0x0158)`
- Size bytes: `344`
- Parent: `CPlayerPawnComponent`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vecSellbackPurchaseEntries` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[SellbackPurchaseEntry\_t](/cs2/dumped_data/schema/server/SellbackPurchaseEntry_t)&gt; | 208 (0xD0) | - | - | - |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayerPawn](/cs2/dumped_data/schema/server/CCSPlayerPawn) | `m_pBuyServices` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CCSPlayer\_BuyServices](/cs2/dumped_data/schema/client/CCSPlayer_BuyServices) | class | - |


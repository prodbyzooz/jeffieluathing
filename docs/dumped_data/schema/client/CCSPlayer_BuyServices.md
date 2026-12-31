> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayer_BuyServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayer\_BuyServices

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `176 (0xB0)`
- Size bytes: `176`
- Parent: `CPlayerPawnComponent`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vecSellbackPurchaseEntries` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[SellbackPurchaseEntry\_t](/cs2/dumped_data/schema/client/SellbackPurchaseEntry_t)&gt; | 72 (0x48) | - | - | - |

## Inherited Fields From CPlayerPawnComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_pComponentGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_CSPlayerPawn](/cs2/dumped_data/schema/client/C_CSPlayerPawn) | `m_pBuyServices` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CCSPlayer\_BuyServices](/cs2/dumped_data/schema/server/CCSPlayer_BuyServices) | class | - |


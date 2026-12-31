> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayerController_ActionTrackingServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayerController\_ActionTrackingServices

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `1120 (0x0460)`
- Size bytes: `1120`
- Parent: `CPlayerControllerComponent`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerControllerComponent](/cs2/dumped_data/schema/server/CPlayerControllerComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_perRoundStats` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSPerRoundStats\_t](/cs2/dumped_data/schema/server/CSPerRoundStats_t)&gt; | 64 (0x40) | - | - | - |
| `m_matchStats` | [CSMatchStats\_t](/cs2/dumped_data/schema/server/CSMatchStats_t) | 200 (0xC8) | - | - | - |
| `m_iNumRoundKills` | [number](/cs2/api_reference/lua/base#number) | 392 (0x0188) | - | - | - |
| `m_iNumRoundKillsHeadshots` | [number](/cs2/api_reference/lua/base#number) | 396 (0x018C) | - | - | - |
| `m_flTotalRoundDamageDealt` | [number](/cs2/api_reference/lua/base#number) | 400 (0x0190) | - | - | - |

## Inherited Fields From CPlayerControllerComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayerController](/cs2/dumped_data/schema/server/CCSPlayerController) | `m_pActionTrackingServices` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CCSPlayerController\_ActionTrackingServices](/cs2/dumped_data/schema/client/CCSPlayerController_ActionTrackingServices) | class | - |


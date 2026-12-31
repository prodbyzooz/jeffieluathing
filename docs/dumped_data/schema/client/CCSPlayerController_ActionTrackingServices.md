> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayerController_ActionTrackingServices"
navbar: dynamic
asidebar: hide
---
# CCSPlayerController\_ActionTrackingServices

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `312 (0x0138)`
- Size bytes: `312`
- Parent: `CPlayerControllerComponent`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CPlayerControllerComponent](/cs2/dumped_data/schema/server/CPlayerControllerComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_perRoundStats` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSPerRoundStats\_t](/cs2/dumped_data/schema/client/CSPerRoundStats_t)&gt; | 64 (0x40) | - | - | - |
| `m_matchStats` | [CSMatchStats\_t](/cs2/dumped_data/schema/client/CSMatchStats_t) | 168 (0xA8) | - | - | - |
| `m_iNumRoundKills` | [number](/cs2/api_reference/lua/base#number) | 296 (0x0128) | - | - | - |
| `m_iNumRoundKillsHeadshots` | [number](/cs2/api_reference/lua/base#number) | 300 (0x012C) | - | - | - |
| `m_flTotalRoundDamageDealt` | [number](/cs2/api_reference/lua/base#number) | 304 (0x0130) | - | - | - |

## Inherited Fields From CPlayerControllerComponent

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayerController](/cs2/dumped_data/schema/client/CCSPlayerController) | `m_pActionTrackingServices` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CCSPlayerController\_ActionTrackingServices](/cs2/dumped_data/schema/server/CCSPlayerController_ActionTrackingServices) | class | - |


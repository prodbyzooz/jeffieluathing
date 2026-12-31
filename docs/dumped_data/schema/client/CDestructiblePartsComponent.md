> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CDestructiblePartsComponent"
navbar: dynamic
asidebar: hide
---
# CDestructiblePartsComponent

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `112 (0x70)`
- Size bytes: `112`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 0 (0x00) | - | - | `MNotSaved` |
| `m_vecDamageTakenByHitGroup` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 72 (0x48) | - | - | - |
| `m_hOwner` | [C\_BaseModelEntity](/cs2/dumped_data/schema/client/C_BaseModelEntity)? | 96 (0x60) | - | - | - |
| `m_pAnimGraphDestructibleGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 104 (0x68) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BaseModelEntity](/cs2/dumped_data/schema/client/C_BaseModelEntity) | `m_pDestructiblePartsSystemComponent` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CDestructiblePartsComponent](/cs2/dumped_data/schema/server/CDestructiblePartsComponent) | class | - |
| Deadlock | client | [CDestructiblePartsComponent](/deadlock/dumped_data/schema/client/CDestructiblePartsComponent) | class | differs |


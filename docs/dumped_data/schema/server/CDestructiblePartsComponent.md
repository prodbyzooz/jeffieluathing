> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CDestructiblePartsComponent"
navbar: dynamic
asidebar: hide
---
# CDestructiblePartsComponent

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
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
| `m_hOwner` | [value.View](/cs2/api_reference/engine/value#valueview) | 96 (0x60) | - | - | - |
| `m_pAnimGraphDestructibleGraphController` | [CAnimGraphControllerPtr](/cs2/dumped_data/schema/server/CAnimGraphControllerPtr) | 104 (0x68) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseModelEntity](/cs2/dumped_data/schema/server/CBaseModelEntity) | `m_pDestructiblePartsSystemComponent` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CDestructiblePartsComponent](/cs2/dumped_data/schema/client/CDestructiblePartsComponent) | class | - |
| Deadlock | server | [CDestructiblePartsComponent](/deadlock/dumped_data/schema/server/CDestructiblePartsComponent) | class | differs |


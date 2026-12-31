> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CChoreoComponent"
navbar: dynamic
asidebar: hide
---
# CChoreoComponent

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `128 (0x80)`
- Size bytes: `128`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_hOwner` | [value.View](/cs2/api_reference/engine/value#valueview) | 48 (0x30) | - | - | - |
| `m_nExernalChoreoGraphCount` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_sActiveExternalChoreoGraphSlotID` | [string](/cs2/api_reference/lua/base#string) | 56 (0x38) | - | - | - |
| `m_nNextSceneEventId` | [number](/cs2/api_reference/lua/base#number) | 112 (0x70) | - | - | - |
| `m_flAllowResponsesEndTime` | [number](/cs2/api_reference/lua/base#number) | 116 (0x74) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseModelEntity](/cs2/dumped_data/schema/server/CBaseModelEntity) | `m_pChoreoComponent` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CChoreoComponent](/cs2/dumped_data/schema/client/CChoreoComponent) | class | - |
| Deadlock | server | [CChoreoComponent](/deadlock/dumped_data/schema/server/CChoreoComponent) | class | differs |


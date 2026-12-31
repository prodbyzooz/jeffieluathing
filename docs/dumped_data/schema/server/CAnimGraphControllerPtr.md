> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimGraphControllerPtr"
navbar: dynamic
asidebar: hide
---
# CAnimGraphControllerPtr

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `8 (0x08)`
- Size bytes: `8`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pController` | [CAnimGraphControllerBase](/cs2/dumped_data/schema/server/CAnimGraphControllerBase)? | 0 (0x00) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseAnimGraph](/cs2/dumped_data/schema/client/CBaseAnimGraph) | `m_pMainGraphController` | client | - |
| [CDestructiblePartsComponent](/cs2/dumped_data/schema/client/CDestructiblePartsComponent) | `m_pAnimGraphDestructibleGraphController` | client | - |
| [CBaseAnimGraph](/cs2/dumped_data/schema/server/CBaseAnimGraph) | `m_pMainGraphController` | server | - |
| [CDestructiblePartsComponent](/cs2/dumped_data/schema/server/CDestructiblePartsComponent) | `m_pAnimGraphDestructibleGraphController` | server | - |
| [CPlayerPawnComponent](/cs2/dumped_data/schema/server/CPlayerPawnComponent) | `m_pComponentGraphController` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CAnimGraphControllerPtr](/deadlock/dumped_data/schema/server/CAnimGraphControllerPtr) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EntitySpottedState_t"
navbar: dynamic
asidebar: hide
---
# EntitySpottedState\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bSpotted` | [boolean](/cs2/api_reference/lua/base#boolean) | 8 (0x08) | - | - | - |
| `m_bSpottedByMask` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 12 (0x0C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CC4](/cs2/dumped_data/schema/server/CC4) | `m_entitySpottedState` | server | - |
| [CCSPlayerPawn](/cs2/dumped_data/schema/server/CCSPlayerPawn) | `m_entitySpottedState` | server | - |
| [CHostage](/cs2/dumped_data/schema/server/CHostage) | `m_entitySpottedState` | server | - |
| [CItemDefuser](/cs2/dumped_data/schema/server/CItemDefuser) | `m_entitySpottedState` | server | - |
| [CPlantedC4](/cs2/dumped_data/schema/server/CPlantedC4) | `m_entitySpottedState` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [EntitySpottedState\_t](/cs2/dumped_data/schema/client/EntitySpottedState_t) | class | - |


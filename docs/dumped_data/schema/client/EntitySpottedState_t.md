> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EntitySpottedState_t"
navbar: dynamic
asidebar: hide
---
# EntitySpottedState\_t

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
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
| [C\_C4](/cs2/dumped_data/schema/client/C_C4) | `m_entitySpottedState` | client | - |
| [C\_CSPlayerPawn](/cs2/dumped_data/schema/client/C_CSPlayerPawn) | `m_entitySpottedState` | client | - |
| [C\_Hostage](/cs2/dumped_data/schema/client/C_Hostage) | `m_entitySpottedState` | client | - |
| [C\_PlantedC4](/cs2/dumped_data/schema/client/C_PlantedC4) | `m_entitySpottedState` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [EntitySpottedState\_t](/cs2/dumped_data/schema/server/EntitySpottedState_t) | class | - |


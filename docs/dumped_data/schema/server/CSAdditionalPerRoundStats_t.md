> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSAdditionalPerRoundStats_t"
navbar: dynamic
asidebar: hide
---
# CSAdditionalPerRoundStats\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `272 (0x0110)`
- Size bytes: `272`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_numChickensKilled` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_killsWhileBlind` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_bombCarrierkills` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flBurnDamageInflicted` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flBlastDamageInflicted` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_iDinks` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_bFreshStartThisRound` | [boolean](/cs2/api_reference/lua/base#boolean) | 24 (0x18) | - | - | - |
| `m_bBombPlantedAndAlive` | [boolean](/cs2/api_reference/lua/base#boolean) | 25 (0x19) | - | - | - |
| `m_nDefuseStarts` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_nHostagePickUps` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_numTeammatesFlashed` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_strAnnotationsWorkshopId` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSAdditionalMatchStats\_t](/cs2/dumped_data/schema/server/CSAdditionalMatchStats_t) | - | server | class |


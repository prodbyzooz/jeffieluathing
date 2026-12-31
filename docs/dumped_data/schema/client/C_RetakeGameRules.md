> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_RetakeGameRules"
navbar: dynamic
asidebar: hide
---
# C\_RetakeGameRules

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `344 (0x0158)`
- Size bytes: `344`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nMatchSeed` | [number](/cs2/api_reference/lua/base#number) | 312 (0x0138) | - | - | - |
| `m_bBlockersPresent` | [boolean](/cs2/api_reference/lua/base#boolean) | 316 (0x013C) | - | - | - |
| `m_bRoundInProgress` | [boolean](/cs2/api_reference/lua/base#boolean) | 317 (0x013D) | - | - | - |
| `m_iFirstSecondHalfRound` | [number](/cs2/api_reference/lua/base#number) | 320 (0x0140) | - | - | - |
| `m_iBombSite` | [number](/cs2/api_reference/lua/base#number) | 324 (0x0144) | - | - | - |
| `m_hBombPlanter` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 328 (0x0148) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_CSGameRules](/cs2/dumped_data/schema/client/C_CSGameRules) | `m_RetakeRules` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CRetakeGameRules](/cs2/dumped_data/schema/server/CRetakeGameRules) | class | - |


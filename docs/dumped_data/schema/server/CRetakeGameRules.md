> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CRetakeGameRules"
navbar: dynamic
asidebar: hide
---
# CRetakeGameRules

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `496 (0x01F0)`
- Size bytes: `496`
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
| `m_hBombPlanter` | [value.View](/cs2/api_reference/engine/value#valueview) | 328 (0x0148) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSGameRules](/cs2/dumped_data/schema/server/CCSGameRules) | `m_RetakeRules` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [C\_RetakeGameRules](/cs2/dumped_data/schema/client/C_RetakeGameRules) | class | - |


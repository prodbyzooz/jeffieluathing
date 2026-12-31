> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBaseIssue"
navbar: dynamic
asidebar: hide
---
# CBaseIssue

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `376 (0x0178)`
- Size bytes: `376`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_szTypeString` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `m_szDetailsString` | [string](/cs2/api_reference/lua/base#string) | 96 (0x60) | - | - | - |
| `m_iNumYesVotes` | [number](/cs2/api_reference/lua/base#number) | 356 (0x0164) | - | - | - |
| `m_iNumNoVotes` | [number](/cs2/api_reference/lua/base#number) | 360 (0x0168) | - | - | - |
| `m_iNumPotentialVotes` | [number](/cs2/api_reference/lua/base#number) | 364 (0x016C) | - | - | - |
| `m_pVoteController` | [CVoteController](/cs2/dumped_data/schema/server/CVoteController)? | 368 (0x0170) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVoteController](/cs2/dumped_data/schema/server/CVoteController) | `m_potentialIssues` | server | - |


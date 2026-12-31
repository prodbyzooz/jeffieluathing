> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CRR_Response"
navbar: dynamic
asidebar: hide
---
# CRR\_Response

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `440 (0x01B8)`
- Size bytes: `440`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Type` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_szResponseName` | [string](/cs2/api_reference/lua/base#string) | 1 (0x01) | - | - | - |
| `m_szMatchingRule` | [string](/cs2/api_reference/lua/base#string) | 193 (0xC1) | - | - | `MNotSaved` |
| `m_Params` | [ResponseParams](/cs2/dumped_data/schema/server/ResponseParams) | 352 (0x0160) | - | - | - |
| `m_fMatchScore` | [number](/cs2/api_reference/lua/base#number) | 384 (0x0180) | - | - | `MNotSaved` |
| `m_bAnyMatchingRulesInCooldown` | [boolean](/cs2/api_reference/lua/base#boolean) | 388 (0x0184) | - | - | `MNotSaved` |
| `m_szSpeakerContext` | [string](/cs2/api_reference/lua/base#string)? | 392 (0x0188) | - | - | `MNotSaved` |
| `m_szWorldContext` | [string](/cs2/api_reference/lua/base#string)? | 400 (0x0190) | - | - | `MNotSaved` |
| `m_Followup` | [ResponseFollowup](/cs2/dumped_data/schema/server/ResponseFollowup) | 408 (0x0198) | - | - | `MNotSaved` |
| `m_recipientFilter` | [string](/cs2/api_reference/lua/base#string) | 436 (0x01B4) | - | - | `MNotSaved` |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CRR\_Response](/deadlock/dumped_data/schema/server/CRR_Response) | class | differs |


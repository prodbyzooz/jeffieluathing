> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ResponseFollowup"
navbar: dynamic
asidebar: hide
---
# ResponseFollowup

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `28 (0x1C)`
- Size bytes: `28`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `followup_concept` | [string](/cs2/api_reference/lua/base#string)? | 0 (0x00) | - | - | - |
| `followup_contexts` | [string](/cs2/api_reference/lua/base#string)? | 8 (0x08) | - | - | - |
| `followup_delay` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `followup_target` | [string](/cs2/api_reference/lua/base#string)? | 20 (0x14) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CRR\_Response](/cs2/dumped_data/schema/server/CRR_Response) | `m_Followup` | server | - |
| [ResponseParams](/cs2/dumped_data/schema/server/ResponseParams) | `m_pFollowup` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ResponseFollowup](/deadlock/dumped_data/schema/server/ResponseFollowup) | class | differs |


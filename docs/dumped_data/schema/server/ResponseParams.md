> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ResponseParams"
navbar: dynamic
asidebar: hide
---
# ResponseParams

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `odds` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `flags` | [number](/cs2/api_reference/lua/base#number) | 18 (0x12) | - | - | - |
| `m_pFollowup` | [ResponseFollowup](/cs2/dumped_data/schema/server/ResponseFollowup)? | 24 (0x18) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CRR\_Response](/cs2/dumped_data/schema/server/CRR_Response) | `m_Params` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ResponseParams](/deadlock/dumped_data/schema/server/ResponseParams) | class | differs |


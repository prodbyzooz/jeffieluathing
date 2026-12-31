> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "modifiedconvars_t"
navbar: dynamic
asidebar: hide
---
# modifiedconvars\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `384 (0x0180)`
- Size bytes: `384`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `pszConvar` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `pszCurrentValue` | [string](/cs2/api_reference/lua/base#string) | 128 (0x80) | - | - | - |
| `pszOrgValue` | [string](/cs2/api_reference/lua/base#string) | 256 (0x0100) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCommentarySystem](/cs2/dumped_data/schema/server/CCommentarySystem) | `m_ModifiedConvars` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [modifiedconvars\_t](/deadlock/dumped_data/schema/server/modifiedconvars_t) | class | differs |


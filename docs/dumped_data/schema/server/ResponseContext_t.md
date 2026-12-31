> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ResponseContext_t"
navbar: dynamic
asidebar: hide
---
# ResponseContext\_t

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
| `m_iszName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_iszValue` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_fExpirationTime` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) | `m_ResponseContexts` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ResponseContext\_t](/deadlock/dumped_data/schema/server/ResponseContext_t) | class | differs |


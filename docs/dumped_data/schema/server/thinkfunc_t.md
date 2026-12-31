> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "thinkfunc_t"
navbar: dynamic
asidebar: hide
---
# thinkfunc\_t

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
| `m_think` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_hFn` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | `MNotSaved` |
| `m_nContext` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 16 (0x10) | - | - | - |
| `m_nNextThinkTick` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_nLastThinkTick` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity) | `m_aThinkFunctions` | client | - |
| [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) | `m_aThinkFunctions` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [thinkfunc\_t](/deadlock/dumped_data/schema/server/thinkfunc_t) | class | differs |


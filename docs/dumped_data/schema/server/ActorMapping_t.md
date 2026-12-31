> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ActorMapping_t"
navbar: dynamic
asidebar: hide
---
# ActorMapping\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sActorName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_hEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSceneEntity](/cs2/dumped_data/schema/server/CSceneEntity) | `m_ActorMap` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ActorMapping\_t](/deadlock/dumped_data/schema/server/ActorMapping_t) | class | differs |


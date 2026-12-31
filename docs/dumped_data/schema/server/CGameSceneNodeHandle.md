> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CGameSceneNodeHandle"
navbar: dynamic
asidebar: hide
---
# CGameSceneNodeHandle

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
| `m_hOwner` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 8 (0x08) | - | - | - |
| `m_name` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 12 (0x0C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CGameSceneNode](/cs2/dumped_data/schema/server/CGameSceneNode) | `m_hParent` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CGameSceneNodeHandle](/cs2/dumped_data/schema/client/CGameSceneNodeHandle) | class | - |
| Deadlock | server | [CGameSceneNodeHandle](/deadlock/dumped_data/schema/server/CGameSceneNodeHandle) | class | differs |


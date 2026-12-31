> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ragdollhierarchyjoint_t"
navbar: dynamic
asidebar: hide
---
# ragdollhierarchyjoint\_t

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
| `parentIndex` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `childIndex` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [ragdoll\_t](/cs2/dumped_data/schema/server/ragdoll_t) | `hierarchyJoints` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ragdollhierarchyjoint\_t](/deadlock/dumped_data/schema/server/ragdollhierarchyjoint_t) | class | differs |


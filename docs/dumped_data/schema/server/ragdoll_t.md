> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ragdoll_t"
navbar: dynamic
asidebar: hide
---
# ragdoll\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `list` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ragdollelement\_t](/cs2/dumped_data/schema/server/ragdollelement_t)&gt; | 0 (0x00) | - | - | - |
| `hierarchyJoints` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ragdollhierarchyjoint\_t](/cs2/dumped_data/schema/server/ragdollhierarchyjoint_t)&gt; | 24 (0x18) | - | - | - |
| `boneIndex` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 48 (0x30) | - | - | - |
| `allowStretch` | [boolean](/cs2/api_reference/lua/base#boolean) | 72 (0x48) | - | - | - |
| `unused` | [boolean](/cs2/api_reference/lua/base#boolean) | 73 (0x49) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CRagdollProp](/cs2/dumped_data/schema/server/CRagdollProp) | `m_ragdoll` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ragdoll\_t](/deadlock/dumped_data/schema/server/ragdoll_t) | class | differs |


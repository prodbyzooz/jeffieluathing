> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ragdollelement_t"
navbar: dynamic
asidebar: hide
---
# ragdollelement\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `originParentSpace` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `parentIndex` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_flRadius` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_nHeight` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [ragdoll\_t](/cs2/dumped_data/schema/server/ragdoll_t) | `list` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ragdollelement\_t](/deadlock/dumped_data/schema/server/ragdollelement_t) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RnHalfEdge_t"
navbar: dynamic
asidebar: hide
---
# RnHalfEdge\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNext` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nTwin` | [number](/cs2/api_reference/lua/base#number) | 1 (0x01) | - | - | - |
| `m_nOrigin` | [number](/cs2/api_reference/lua/base#number) | 2 (0x02) | - | - | - |
| `m_nFace` | [number](/cs2/api_reference/lua/base#number) | 3 (0x03) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [RnHull\_t](/cs2/dumped_data/schema/physicslib/RnHull_t) | `m_Edges` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [RnHalfEdge\_t](/deadlock/dumped_data/schema/physicslib/RnHalfEdge_t) | class | differs |


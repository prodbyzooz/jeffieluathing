> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RnCompoundTreeNode_t"
navbar: dynamic
asidebar: hide
---
# RnCompoundTreeNode\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `28 (0x1C)`
- Size bytes: `28`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vMin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `m_nType` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "3 (offset not encoded by schema)" |
| `m_nSubtreeEndOrCompoundId` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "29 (offset not encoded by schema)" |
| `m_vMax` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 12 (0x0C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [RnCompoundTree\_t](/cs2/dumped_data/schema/physicslib/RnCompoundTree_t) | `m_Nodes` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [RnCompoundTreeNode\_t](/deadlock/dumped_data/schema/physicslib/RnCompoundTreeNode_t) | class | differs |


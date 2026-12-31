> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimFoot"
navbar: dynamic
asidebar: hide
---
# CAnimFoot

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_vBallOffset` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 8 (0x08) | - | - | - |
| `m_vHeelOffset` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 20 (0x14) | - | - | - |
| `m_ankleBoneIndex` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_toeBoneIndex` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimSkeleton](/cs2/dumped_data/schema/modellib/CAnimSkeleton) | `m_feet` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CAnimFoot](/deadlock/dumped_data/schema/modellib/CAnimFoot) | class | differs |


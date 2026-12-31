> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CInfoChoreoAnchorPosition"
navbar: dynamic
asidebar: hide
---
# CInfoChoreoAnchorPosition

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
| `m_vOriginLS` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `m_qAnglesLS` | [Quaternion](/cs2/api_reference/mathlib/quaternion#quaternion-1) | 16 (0x10) | - | - | - |
| `m_vExtentsMin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 32 (0x20) | - | - | - |
| `m_vExtentsMax` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 44 (0x2C) | - | - | - |
| `m_flRadius` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_bOnlyWarpPosition` | [boolean](/cs2/api_reference/lua/base#boolean) | 60 (0x3C) | - | - | - |
| `m_hParent` | [value.View](/cs2/api_reference/engine/value#valueview) | 64 (0x40) | - | - | - |
| `m_nShapeType` | [CInfoChoreoLocatorShapeType\_t](/cs2/dumped_data/schema/server/CInfoChoreoLocatorShapeType_t) | 68 (0x44) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CInfoChoreoAnchor](/cs2/dumped_data/schema/server/CInfoChoreoAnchor) | `m_vecTargetEntries` | server | - |
| [CInfoChoreoAnchor](/cs2/dumped_data/schema/server/CInfoChoreoAnchor) | `m_vecTargetWarps` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CInfoChoreoAnchorPosition](/deadlock/dumped_data/schema/server/CInfoChoreoAnchorPosition) | class | differs |


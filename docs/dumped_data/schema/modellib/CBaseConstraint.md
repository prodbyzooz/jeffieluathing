> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBaseConstraint"
navbar: dynamic
asidebar: hide
---
# CBaseConstraint

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `CBoneConstraintBase`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [CBoneConstraintBase](/cs2/dumped_data/schema/modellib/CBoneConstraintBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `m_vUpVector` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 40 (0x28) | - | - | - |
| `m_slaves` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CConstraintSlave](/cs2/dumped_data/schema/modellib/CConstraintSlave)&gt; | 56 (0x38) | - | - | - |
| `m_targets` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CConstraintTarget](/cs2/dumped_data/schema/modellib/CConstraintTarget)&gt; | 72 (0x48) | - | - | - |

## Inherited Fields From CBoneConstraintBase

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAimConstraint](/cs2/dumped_data/schema/modellib/CAimConstraint) | - | modellib | class |
| [CBoneConstraintPoseSpaceBone](/cs2/dumped_data/schema/modellib/CBoneConstraintPoseSpaceBone) | - | modellib | class |
| [CMorphConstraint](/cs2/dumped_data/schema/modellib/CMorphConstraint) | - | modellib | class |
| [COrientConstraint](/cs2/dumped_data/schema/modellib/COrientConstraint) | - | modellib | class |
| [CParentConstraint](/cs2/dumped_data/schema/modellib/CParentConstraint) | - | modellib | class |
| [CPointConstraint](/cs2/dumped_data/schema/modellib/CPointConstraint) | - | modellib | class |
| [CRenderMesh](/cs2/dumped_data/schema/modellib/CRenderMesh) | `m_constraints` | modellib | - |
| [CTiltTwistConstraint](/cs2/dumped_data/schema/modellib/CTiltTwistConstraint) | - | modellib | class |
| [CTwistConstraint](/cs2/dumped_data/schema/modellib/CTwistConstraint) | - | modellib | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CBaseConstraint](/deadlock/dumped_data/schema/modellib/CBaseConstraint) | class | differs |


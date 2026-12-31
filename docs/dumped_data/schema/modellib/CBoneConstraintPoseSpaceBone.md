> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBoneConstraintPoseSpaceBone"
navbar: dynamic
asidebar: hide
---
# CBoneConstraintPoseSpaceBone

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `136 (0x88)`
- Size bytes: `136`
- Parent: `CBaseConstraint`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [CBaseConstraint](/cs2/dumped_data/schema/modellib/CBaseConstraint) (class)
- [CBoneConstraintBase](/cs2/dumped_data/schema/modellib/CBoneConstraintBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_inputList` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CBoneConstraintPoseSpaceBone.Input\_t](/cs2/dumped_data/schema/modellib/CBoneConstraintPoseSpaceBone::Input_t)&gt; | 96 (0x60) | - | - | - |

## Inherited Fields From CBoneConstraintBase

No fields.

## Inherited Fields From CBaseConstraint

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `m_vUpVector` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 40 (0x28) | - | - | - |
| `m_slaves` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CConstraintSlave](/cs2/dumped_data/schema/modellib/CConstraintSlave)&gt; | 56 (0x38) | - | - | - |
| `m_targets` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CConstraintTarget](/cs2/dumped_data/schema/modellib/CConstraintTarget)&gt; | 72 (0x48) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CBoneConstraintPoseSpaceBone](/deadlock/dumped_data/schema/modellib/CBoneConstraintPoseSpaceBone) | class | differs |


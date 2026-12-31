> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VPhysXAggregateData_t"
navbar: dynamic
asidebar: hide
---
# VPhysXAggregateData\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `336 (0x0150)`
- Size bytes: `336`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nFlags` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nRefCounter` | [number](/cs2/api_reference/lua/base#number) | 2 (0x02) | - | - | - |
| `m_bCompoundsPacked` | [boolean](/cs2/api_reference/lua/base#boolean) | 4 (0x04) | - | - | - |
| `m_bonesHash` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 8 (0x08) | - | - | - |
| `m_boneNames` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 32 (0x20) | - | - | - |
| `m_indexNames` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 56 (0x38) | - | - | - |
| `m_indexHash` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 80 (0x50) | - | - | - |
| `m_bindPose` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[matrix3x4a\_t](/cs2/api_reference/mathlib/matrix3x4#matrix3x4a_t)&gt; | 104 (0x68) | - | - | - |
| `m_parts` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[VPhysXBodyPart\_t](/cs2/dumped_data/schema/modellib/VPhysXBodyPart_t)&gt; | 128 (0x80) | - | - | - |
| `m_shapeMarkups` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[PhysShapeMarkup\_t](/cs2/dumped_data/schema/modellib/PhysShapeMarkup_t)&gt; | 152 (0x98) | - | - | - |
| `m_constraints2` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[VPhysXConstraint2\_t](/cs2/dumped_data/schema/modellib/VPhysXConstraint2_t)&gt; | 176 (0xB0) | - | - | - |
| `m_joints` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[VPhysXJoint\_t](/cs2/dumped_data/schema/modellib/VPhysXJoint_t)&gt; | 200 (0xC8) | - | - | - |
| `m_pFeModel` | [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t)? | 224 (0xE0) | - | - | - |
| `m_boneParents` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 232 (0xE8) | - | - | - |
| `m_surfacePropertyHashes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 256 (0x0100) | - | - | - |
| `m_collisionAttributes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[VPhysXCollisionAttributes\_t](/cs2/dumped_data/schema/modellib/VPhysXCollisionAttributes_t)&gt; | 280 (0x0118) | - | - | - |
| `m_debugPartNames` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 304 (0x0130) | - | - | - |
| `m_embeddedKeyvalues` | [string](/cs2/api_reference/lua/base#string) | 328 (0x0148) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [VPhysXAggregateData\_t](/deadlock/dumped_data/schema/modellib/VPhysXAggregateData_t) | class | differs |


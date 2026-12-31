> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ModelSkeletonData_t"
navbar: dynamic
asidebar: hide
---
# ModelSkeletonData\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `168 (0xA8)`
- Size bytes: `168`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_boneName` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 0 (0x00) | - | - | - |
| `m_nParent` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 24 (0x18) | - | - | - |
| `m_boneSphere` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 48 (0x30) | - | - | - |
| `m_nFlag` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 72 (0x48) | - | - | - |
| `m_bonePosParent` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[Vector](/cs2/api_reference/mathlib/vector#vector-1)&gt; | 96 (0x60) | - | - | - |
| `m_boneRotParent` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[QuaternionStorage](/cs2/api_reference/mathlib/quaternion#quaternionstorage)&gt; | 120 (0x78) | - | - | - |
| `m_boneScaleParent` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 144 (0x90) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PermModelData\_t](/cs2/dumped_data/schema/modellib/PermModelData_t) | `m_modelSkeleton` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [ModelSkeletonData\_t](/deadlock/dumped_data/schema/modellib/ModelSkeletonData_t) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RnSoftbodyCapsule_t"
navbar: dynamic
asidebar: hide
---
# RnSoftbodyCapsule\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vCenter` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[Vector](/cs2/api_reference/mathlib/vector#vector-1), 2&gt; | 0 (0x00) | - | - | - |
| `m_flRadius` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_nParticle` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 28 (0x1C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysSoftbodyDesc\_t](/cs2/dumped_data/schema/modellib/PhysSoftbodyDesc_t) | `m_Capsules` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [RnSoftbodyCapsule\_t](/deadlock/dumped_data/schema/physicslib/RnSoftbodyCapsule_t) | class | differs |


> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RnCapsule_t"
navbar: dynamic
asidebar: hide
---
# RnCapsule\_t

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
| `m_vCenter` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[Vector](/cs2/api_reference/mathlib/vector#vector-1), 2&gt; | 0 (0x00) | - | - | - |
| `m_flRadius` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [RnCapsuleDesc\_t](/cs2/dumped_data/schema/physicslib/RnCapsuleDesc_t) | `m_Capsule` | physicslib | - |
| [RnCompound\_t](/cs2/dumped_data/schema/physicslib/RnCompound_t) | `m_Capsules` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [RnCapsule\_t](/deadlock/dumped_data/schema/physicslib/RnCapsule_t) | class | differs |


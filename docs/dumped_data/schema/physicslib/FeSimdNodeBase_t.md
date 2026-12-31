> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeSimdNodeBase_t"
navbar: dynamic
asidebar: hide
---
# FeSimdNodeBase\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `112 (0x70)`
- Size bytes: `112`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `nNode` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 0 (0x00) | - | - | - |
| `nNodeX0` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 8 (0x08) | - | - | - |
| `nNodeX1` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 16 (0x10) | - | - | - |
| `nNodeY0` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 24 (0x18) | - | - | - |
| `nNodeY1` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 32 (0x20) | - | - | - |
| `nDummy` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 40 (0x28) | - | - | - |
| `qAdjust` | [FourQuaternions](/cs2/dumped_data/schema/mathlib_extended/FourQuaternions) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_SimdNodeBases` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeSimdNodeBase\_t](/deadlock/dumped_data/schema/physicslib/FeSimdNodeBase_t) | class | differs |


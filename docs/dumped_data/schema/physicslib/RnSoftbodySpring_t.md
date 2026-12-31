> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RnSoftbodySpring_t"
navbar: dynamic
asidebar: hide
---
# RnSoftbodySpring\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `8 (0x08)`
- Size bytes: `8`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nParticle` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 0 (0x00) | - | - | - |
| `m_flLength` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysSoftbodyDesc\_t](/cs2/dumped_data/schema/modellib/PhysSoftbodyDesc_t) | `m_Springs` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [RnSoftbodySpring\_t](/deadlock/dumped_data/schema/physicslib/RnSoftbodySpring_t) | class | differs |


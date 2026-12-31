> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeHingeLimit_t"
navbar: dynamic
asidebar: hide
---
# FeHingeLimit\_t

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
| `nNode` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 6&gt; | 0 (0x00) | - | - | - |
| `nFlags` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `flWeight4` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `flWeight5` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `flAngleCenter` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `flAngleExtents` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_HingeLimits` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeHingeLimit\_t](/deadlock/dumped_data/schema/physicslib/FeHingeLimit_t) | class | differs |


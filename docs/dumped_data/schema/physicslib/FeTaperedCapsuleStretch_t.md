> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeTaperedCapsuleStretch_t"
navbar: dynamic
asidebar: hide
---
# FeTaperedCapsuleStretch\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `nNode` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 0 (0x00) | - | - | - |
| `nCollisionMask` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `nDummy` | [number](/cs2/api_reference/lua/base#number) | 6 (0x06) | - | - | `MPropertySuppressField` |
| `flRadius` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_TaperedCapsuleStretches` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeTaperedCapsuleStretch\_t](/deadlock/dumped_data/schema/physicslib/FeTaperedCapsuleStretch_t) | class | differs |


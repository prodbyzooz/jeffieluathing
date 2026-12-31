> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeTwistConstraint_t"
navbar: dynamic
asidebar: hide
---
# FeTwistConstraint\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `12 (0x0C)`
- Size bytes: `12`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `nNodeOrient` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `nNodeEnd` | [number](/cs2/api_reference/lua/base#number) | 2 (0x02) | - | - | - |
| `flTwistRelax` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `flSwingRelax` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_Twists` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeTwistConstraint\_t](/deadlock/dumped_data/schema/physicslib/FeTwistConstraint_t) | class | differs |


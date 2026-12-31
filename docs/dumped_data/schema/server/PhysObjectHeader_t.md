> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PhysObjectHeader_t"
navbar: dynamic
asidebar: hide
---
# PhysObjectHeader\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `type` | [PhysInterfaceId\_t](/cs2/dumped_data/schema/vphysics2/PhysInterfaceId_t) | 0 (0x00) | - | - | - |
| `hEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 4 (0x04) | - | - | - |
| `fieldName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `bSaveObject` | [boolean](/cs2/api_reference/lua/base#boolean) | 16 (0x10) | - | - | - |
| `modelName` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `bbox` | [AABB\_t](/cs2/api_reference/mathlib/aabb#aabb_t) | 32 (0x20) | - | - | - |
| `sphere` | [physics\_save\_sphere\_t](/cs2/dumped_data/schema/server/physics_save_sphere_t) | 56 (0x38) | - | - | - |
| `iCollide` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [PhysObjectHeader\_t](/deadlock/dumped_data/schema/server/PhysObjectHeader_t) | class | differs |


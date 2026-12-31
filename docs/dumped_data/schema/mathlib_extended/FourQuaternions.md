> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FourQuaternions"
navbar: dynamic
asidebar: hide
---
# FourQuaternions

Schema class in module `mathlib_extended`.

## Summary

- Kind: `class`
- Module: `mathlib_extended`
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
| `x` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `y` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | - |
| `z` | [value.View](/cs2/api_reference/engine/value#valueview) | 32 (0x20) | - | - | - |
| `w` | [value.View](/cs2/api_reference/engine/value#valueview) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [FeSimdNodeBase\_t](/cs2/dumped_data/schema/physicslib/FeSimdNodeBase_t) | `qAdjust` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | mathlib\_extended | [FourQuaternions](/deadlock/dumped_data/schema/mathlib_extended/FourQuaternions) | class | differs |


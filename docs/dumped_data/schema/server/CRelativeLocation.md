> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CRelativeLocation"
navbar: dynamic
asidebar: hide
---
# CRelativeLocation

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Type` | [RelativeLocationType\_t](/cs2/dumped_data/schema/server/RelativeLocationType_t) | 24 (0x18) | - | - | - |
| `m_vRelativeOffset` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 28 (0x1C) | - | - | - |
| `m_vWorldSpacePos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 40 (0x28) | - | - | - |
| `m_hEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 52 (0x34) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CRelativeLocation](/deadlock/dumped_data/schema/server/CRelativeLocation) | class | differs |


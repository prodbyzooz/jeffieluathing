> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MoodAnimation_t"
navbar: dynamic
asidebar: hide
---
# MoodAnimation\_t

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyArrayElementNameKey`: "m\_sName"

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sName` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | `MPropertyDescription`: "Name of the animation" |
| `m_flWeight` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyDescription`: "Weight of the animation, higher numbers get picked more" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [MoodAnimationLayer\_t](/cs2/dumped_data/schema/animationsystem/MoodAnimationLayer_t) | `m_layerAnimations` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [MoodAnimation\_t](/deadlock/dumped_data/schema/animationsystem/MoodAnimation_t) | class | differs |


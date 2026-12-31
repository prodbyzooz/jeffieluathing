> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleControlPointDriver_t"
navbar: dynamic
asidebar: hide
---
# ParticleControlPointDriver\_t

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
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
| `m_iControlPoint` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_iAttachType` | [ParticleAttachment\_t](/cs2/dumped_data/schema/animationsystem/ParticleAttachment_t) | 16 (0x10) | - | - | - |
| `m_attachmentName` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `m_vecOffset` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 32 (0x20) | - | - | - |
| `m_angOffset` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 44 (0x2C) | - | - | - |
| `m_entityName` | [string](/cs2/api_reference/lua/base#string) | 56 (0x38) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [ParticleControlPointConfiguration\_t](/cs2/dumped_data/schema/particles/ParticleControlPointConfiguration_t) | `m_drivers` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleControlPointDriver\_t](/deadlock/dumped_data/schema/particles/ParticleControlPointDriver_t) | class | differs |


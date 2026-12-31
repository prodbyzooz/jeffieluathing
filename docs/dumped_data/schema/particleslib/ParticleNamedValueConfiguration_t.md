> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleNamedValueConfiguration_t"
navbar: dynamic
asidebar: hide
---
# ParticleNamedValueConfiguration\_t

Schema class in module `particleslib`.

## Summary

- Kind: `class`
- Module: `particleslib`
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
| `m_ConfigName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_ConfigValue` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | - |
| `m_BoundValuePath` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `m_iAttachType` | [ParticleAttachment\_t](/cs2/dumped_data/schema/animationsystem/ParticleAttachment_t) | 32 (0x20) | - | - | - |
| `m_strEntityScope` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | - |
| `m_strAttachmentName` | [string](/cs2/api_reference/lua/base#string) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [ParticleNamedValueSource\_t](/cs2/dumped_data/schema/particleslib/ParticleNamedValueSource_t) | `m_DefaultConfig` | particleslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [ParticleNamedValueConfiguration\_t](/deadlock/dumped_data/schema/particleslib/ParticleNamedValueConfiguration_t) | class | differs |


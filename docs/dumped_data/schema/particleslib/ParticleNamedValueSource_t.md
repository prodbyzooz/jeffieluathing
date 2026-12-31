> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleNamedValueSource_t"
navbar: dynamic
asidebar: hide
---
# ParticleNamedValueSource\_t

Schema class in module `particleslib`.

## Summary

- Kind: `class`
- Module: `particleslib`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_IsPublic` | [boolean](/cs2/api_reference/lua/base#boolean) | 8 (0x08) | - | - | - |
| `m_ValueType` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | `MFgdFromSchemaCompletelySkipField` |
| `m_DefaultConfig` | [ParticleNamedValueConfiguration\_t](/cs2/dumped_data/schema/particleslib/ParticleNamedValueConfiguration_t) | 40 (0x28) | - | - | `MFgdFromSchemaCompletelySkipField` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParticleSystemDefinition](/cs2/dumped_data/schema/particles/CParticleSystemDefinition) | `m_NamedValueLocals` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [ParticleNamedValueSource\_t](/deadlock/dumped_data/schema/particleslib/ParticleNamedValueSource_t) | class | differs |


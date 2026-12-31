> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CParticleModelInput"
navbar: dynamic
asidebar: hide
---
# CParticleModelInput

Schema class in module `particleslib`.

## Summary

- Kind: `class`
- Module: `particleslib`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `CParticleInput`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyCustomEditor`: "ModelInput()"
- `MCustomFGDMetadata`: "\{ KV3DefaultTestFnName = 'CParticleModelInputDefaultTestFunc' \}"

## Inheritance

- [CParticleInput](/cs2/dumped_data/schema/particleslib/CParticleInput) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nType` | [ParticleModelType\_t](/cs2/dumped_data/schema/particleslib/ParticleModelType_t) | 16 (0x10) | - | - | - |
| `m_NamedValue` | [value.View](/cs2/api_reference/engine/value#valueview) | 24 (0x18) | - | - | - |
| `m_nControlPoint` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |

## Inherited Fields From CParticleInput

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [CParticleModelInput](/deadlock/dumped_data/schema/particleslib/CParticleModelInput) | class | differs |

